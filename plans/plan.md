# June Night Shift: implementation plan

Written 2026-12-21; submissions close **Wed Dec 23, 11:59 PM IST**.
- Facts and `[ref]` tags point to `research.md` in this folder; every tag resolves to a URL in its References list.
- Design choices are marked as choices.
- Anything not documented is marked **unverified**, with a smoke test to settle it.

---

## 0. Ground rules (they decide everything else)

1. **Build it with Tirion.**
   - "Tirion has to be the main tool you build with. List any other tools you used in your README" [ns].
   - So the owner (or a session driving Tirion) writes this code with Tirion in the dev container. This plan is the spec handed to Tirion ("Plan first, then build").
   - Any code drafted by another agent must be listed in the README.
2. **Run everything in Docker.**
   - No `node`/`npm` on the Mac.
   - Tirion runs as the Linux CLI inside the dev container. Linux musl builds exist; the installer installs the CLI alone without a GUI [t-readme] [t-platforms].
   - Don't use Tirion Desktop on the Mac: it would run shell commands, such as `npm test`, on the host.
3. **Nothing is faked.**
   - "Faked logs, staged demos … mean disqualification" [ns-rules].
   - The 6-hour run processes real history and live merges of real repos the owner owns (§4).
4. **The crew never posts anywhere.**
   - It opens or updates **draft** PRs on the owner's own repos and writes files.
   - Social posts are drafts in `runs/…/posts/`. The owner posts them by hand.
   - It never merges.
5. **No secrets in the repo.**
   - Secrets live in `.env` (gitignored) and in GitHub Actions secrets.
   - Logs never print tokens.

---

## 1. What it does (one paragraph for the README)

June Night Shift is an overnight crew for developers who build in public. Each night it works through each configured repo one day at a time:
- **Scout** gathers the day's merged PRs, releases and CI results.
- **Scribe** writes the CHANGELOG entry, the release notes and a brief for the docs that drifted.
- **Tirion** (headless) makes the file edits.
- **Checker** waits for CI and the SonarQube quality gate, hands failures back to Tirion once, and decides whether the PR is ready or needs a human.
- **Herald** writes the morning report and "here's what I shipped" drafts for X and LinkedIn.

Work is checkpointed after every step, so a killed process picks up from the last finished step.

---

## 2. Repo layout

```
june-night-shift/                    # public repo, Apache-2.0 (rules: open-source license) [ns-rules]
├─ README.md                         # what/why/how to run, pull-the-plug instructions, tools used, badges
├─ LICENSE
├─ CHANGELOG.md                      # maintained by the crew itself (dogfood target #1)
├─ .env.example                      # names only, no values
├─ .gitignore                        # .env, state/, .worktrees/, coverage/, node_modules/
├─ Dockerfile
├─ compose.yaml
├─ package.json                      # "type": "module"; pinned @future-agi/omega-* 1.8.3
├─ package-lock.json
├─ tsconfig.json
├─ sonar-project.properties
├─ .github/workflows/ci.yml          # tests + coverage + SonarQube scan
├─ config/nightshift.json            # repos, cadence, limits, model (no secrets)
├─ prompts/                          # agent instructions as files (scout.md, scribe.md, checker.md, herald.md)
├─ src/
│  ├─ main.ts                        # boot → recover → loop(tick) forever
│  ├─ config.ts                      # load + validate config/nightshift.json
│  ├─ clock.ts                       # IST formatting (Intl timeZone "Asia/Kolkata"), sleepUntil
│  ├─ schedule.ts                    # Omega schedules + queue port → ledger
│  ├─ ledger.ts                      # state/ledger.json: shifts + report jobs (atomic tmp+rename writes)
│  ├─ crew/
│  │  ├─ agents.ts                   # Scout, Scribe, Checker, Herald specs (tools: [])
│  │  ├─ shift-workflow.ts           # defineWorkflow for one shift (§3.2)
│  │  ├─ morning-workflow.ts         # defineWorkflow for the morning report (§6)
│  │  └─ runner.ts                   # AgentWorkflowRunner + checkpoint saver + journal + resume
│  ├─ tools/
│  │  ├─ github.ts                   # REST via fetch: collect day, branch, commit, PR upsert, labels, comments, check runs
│  │  ├─ git.ts                      # worktrees, diff allowlist guard, commit-with-trailer, push (no token in URLs)
│  │  ├─ tirion.ts                   # Omega SubagentSupervisor + shell profile for `tirion --prompt` (§3.4)
│  │  └─ files.ts                    # write runs/<night>/... idempotently (write-by-key)
│  ├─ log/nightlog.ts                # human log + events.jsonl + heartbeats + restart detection
│  └─ demo/                          # keyless demo: scripted models + local bare-repo fixture + fake tirion script
├─ test/                             # node:test or vitest; scripted Omega models (no keys); ≥80% coverage on new code
├─ runs/                             # committed: the real night logs and reports
└─ state/                            # gitignored: ledger, checkpoints, journals, tirion sessions
```

**Dependencies:**
- `@future-agi/omega-core@1.8.3`, `@future-agi/omega-sdk@1.8.3` and `@future-agi/omega-memory@1.8.3`: the rules' three packages, never `@omega/*` [ns] [o-install].
- omega-sdk has a peer dependency `react >=18` [npm-sdk].
- Dev dependencies: `typescript` and a coverage tool that emits `coverage/lcov.info`. Which tool, and whether it maps TS paths correctly, is **unverified**: smoke-test it.
- Run TS with Node 22.18+ type stripping (`node src/main.ts`) or `tsx`; both are documented for Omega projects [o-install].

---

## 3. The Omega crew

### 3.1 Units of work

| Unit | Key (idempotency) | Durable record |
|---|---|---|
| **Shift** = one repo × one day window | `scheduleRunKey` = `changelog:<owner/repo>::shift::<nextEpochId>`, Omega's own key format [core-dts] [o41] | ledger entry + `state/checkpoints/<key>.json` + `state/journal/<key>.json` |
| **Morning report** = one per night | `morning::report::<epochId>` | same |

Design choice: use workflow checkpoints (cookbook 39) for steps, the runtime tool journal for tool calls, and idempotency keys for every external effect. These are the three layers Omega documents [o-dur] [o39] [o-dro].

### 3.2 Shift workflow (one superstep per step, so every step boundary is checkpointed)

```
input
 └─ scout_collect   TOOL  readOnly   GitHub REST: merged PRs, releases, workflow runs in [dayStart, dayEnd); current CHANGELOG.md; docs file list
     ├─(quiet=true)─ quiet_day OUTPUT  → log "quiet day", no model call
     └─(quiet=false)
        scout        AGENT Scout     classify changes (user-facing / internal / breaking / docs-affecting) → JSON
        scribe       AGENT Scribe    CHANGELOG entry + release-notes paragraph + per-file docs brief → JSON
        scribe_apply TOOL  idempotent  worktree on branch night-shift/<night>; hand brief to Tirion (headless);
                                      allowlist-guard the diff; commit w/ trailer; push; upsert DRAFT PR
        checker_gate TOOL  idempotent  wait for PR checks (CI + "SonarCloud Code Analysis"); if red → one Tirion fix
                                      attempt with the failing checks' summaries → push → wait again
        checker      AGENT Checker   read gate result + diff stats + Tirion outcome → verdict JSON {ready, needsYou[], notes}
        checker_mark TOOL  idempotent  label PR night-shift:gate-passed | night-shift:needs-you; one PR comment per shift (marker)
        herald       AGENT Herald    shift summary + 1 post bullet (June voice) → JSON
        herald_write TOOL  idempotent  runs/<night>/shifts/<key>.json (write-by-key)
        final        OUTPUT
```

**Handoffs:**
- Each agent's answer flows to the next step through workflow templates (`{{nodes.scout.content}}`). This is Omega's documented way to chain steps [o39] [o-wf].
- The log names each handoff, for example `scout → scribe: 3 user-facing changes`. Judges score "clear roles that hand work to each other" [ns].

**Agents:**
- Each agent is `agent({ id, name, instructions, model, tools: [] })`.
- `tools: []` puts each agent under the strict allowlist, so no agent can call GitHub or Tirion itself. Only deterministic tool steps touch the outside world [o39].
- Don't set `temperature`. Leave sampling to the provider (smoke-test the model call, §10).

**Branching:** the quiet-day branch uses conditional edges on `output.content.quiet` (`equals`) [o-wf].
- Fallback if conditional edges misbehave in 1.8.3: keep the graph linear and have each step no-op on `quiet`.
- **Unverified for our exact graph:** cover it with a unit test.

**JSON from agents:**
- `agentStep` has no output-schema option [core-dts].
- The next tool step parses the agent's JSON and validates it with a small schema check.
- On invalid JSON it returns `{ needsYou: "agent output unreadable" }` (`failOnError: false`), so the morning report says so honestly instead of the shift crashing.
- Agent steps get `retry: { maxAttempts: 2, backoffMs: 2000 }` against provider errors [o39].

### 3.3 Durability: what happens on SIGKILL

```ts
// runner.ts (shape only; check every name against the installed 1.8.3 .d.ts)
const runner = new AgentWorkflowRunner({
  runtime,                                   // new OmegaRuntime({ tools, providers })
  agents: [scout, scribe, checker, herald],
  journal: { store: new FileOmegaDurableTaskJournalStore(`state/journal/${key}.json`), runId: key },
  onEvent: async (e) => {                    // awaited before the next superstep → write-through
    nightlog.event(key, e);                  // human line + events.jsonl
    if (e.kind === "workflow.checkpointed") saveAtomic(`state/checkpoints/${key}.json`,
      { workflowRunId: e.workflowRunId, checkpoint: e.checkpoint });   // tmp + rename
  }
});
// boot: for each ledger shift not done
const saved = readIfExists(`state/checkpoints/${key}.json`);
const out = saved
  ? await runner.resume(shiftWorkflow, { input: saved.checkpoint.state.input }, { checkpoint: saved.checkpoint })
  : await runner.run(shiftWorkflow, { input });
```

The pattern is from cookbook 39, the official reference [o39].

**Guarantees:**
- **Finished steps never rerun.** Resume starts at the checkpoint's next nodes with the saved outputs [o39] [o-wfx].
- **Finished tool calls replay from the journal**, not the API [o-dro].
- **The in-flight step reruns**, which Omega documents [o39]. Every side-effect tool declares `annotations: { idempotent: true }`, so the journal lets it rerun instead of failing with "external effect is indeterminate" [o-dro] [core-dts]. The tool itself is check-then-act:

| Tool | Idempotency key and check |
|---|---|
| branch | `night-shift/<night-date>`; create only if missing |
| Tirion apply | skip entirely if the remote branch already has a commit with trailer `Night-Shift-Shift: <key>` |
| commit | trailer `Night-Shift-Shift: <key>`; commit only if not present |
| PR | look up an open PR by head branch first; create only if none |
| PR comment | body contains `<!-- night-shift:<key>:verdict -->`; edit, don't add |
| fix attempt | trailer `Night-Shift-Fix: <key>#1` |
| files | `runs/<night>/shifts/<key>.json`, overwritten by key |

- **Model turns already answered aren't paid again**, because resume continues from the checkpoint rather than rerunning the agent [o-rt].
- **Honest limit, said in the README and the report:** an agent step that was mid-call when killed is asked again (one extra model call), and an in-flight Tirion run is redone (its commit trailer makes the end state the same).
- **Single instance:** one container. A second delivery of the same `runId` fails with `OMEGA_RUN_IN_PROGRESS` [o-rt].

### 3.4 Tirion as the crew's hands (cookbook 52 pattern)

```ts
// tools/tirion.ts (shape only)
const profile = createShellSubagentProfile({
  id: "tirion", name: "Tirion (headless)",
  command: "tirion",
  args: ["--prompt", "Do the task given on stdin. Edit only the files it names. Run the tests if the repo has them. Do not commit or push.",
         "--prompt-permission-mode", "fail-on-ask", "--format", "result-json", "--timeout", String(cfg.tirion.timeoutSeconds)],
  env: { TIRION_HOME: "/home/node/.tirion" },   // + TIRION_VORTEX_CLOUD/ORGANIZATION/PROJECT only if Vortex is available
  timeoutMs: (cfg.tirion.timeoutSeconds + 120) * 1000
});
const sandbox = new LocalSandbox({ mode: "local", root: worktreeDir, inheritEnv: false,
  secretEnv: ["ANTHROPIC_API_KEY", "TIRION_VORTEX_TOKEN"] });           // nothing else leaks [o-cli-agents]
const sup = new SubagentSupervisor({ store: new FileSubagentSessionStore("state/tirion-sessions.json") });
const session = await sup.start({ task: briefMarkdown, profile, sandbox });
const done = await sup.wait(session.id);   // succeeded | failed | timed_out | cancelled  [o52]
// parse done.result stdout → result-json: final_text, outcome, session_id, usage  [t-auto]
```

Facts this relies on:
- **Headless, non-interactive:** `--prompt` with piped stdin. `fail-on-ask` refuses anything that would ask a human and exits 1, so nobody is ever asked [t-auto] [ns].
- **Exit codes:** exit 75 means the provider connection was lost and a rerun is safe. Retry once on 75 only [t-auto].
- **After Tirion runs:**
  - `git diff --name-only` must be a subset of the repo's `allowedPaths` (CHANGELOG.md, docs/**, README.md, examples/**). Otherwise discard the worktree changes and mark the shift `needs-you: unexpected file changes`.
  - Only then commit and push.
  - This is the "can a real team trust it" guard [ns].
- **SonarQube from inside Tirion:**
  - **If** the org has Vortex: set `TIRION_VORTEX_*` in the crew env and gate with `tirion vortex status || mode=no-vortex` [t-vortex].
  - **On the Free plan (expected):** Vortex isn't offered [sq-vortex]. Tirion still gets Sonar's tools from the hosted MCP server, added once via `/config mcp-servers` → Add SonarQube in the dev container and saved in the shared `TIRION_HOME` volume [t-mcp] [sq-mcp] [sq-plans].
  - The fix prompt tells Tirion to read the PR's SonarQube issues with those tools.
  - Whether MCP tools run under `fail-on-ask` is **unverified**: MCP tools "ask" at the Workspace level [t-access]. Add an allow rule in `[permissions]` for the SonarQube MCP read tools, or pass the issues in the brief instead. The Checker gets them from the GitHub check run's summary.

### 3.5 Checker's gate

- **What it reads:** the PR head commit's GitHub check runs, which are public for public repos [gh-checks]:
  - the target repo's CI job, whose scan step uses `sonar.qualitygate.wait=true`, so a red gate fails the job [sq-gha];
  - the `SonarCloud Code Analysis` check [sq-ghint].
- **Polling:** every 30 s, timeout 15 min.
- **On red:** fetch the failing checks' output summary and hand it to Tirion once (`maxFixAttempts: 1`, configurable), push, poll again.
- **What it records:** `passed | failed-after-fix | no-checks | timeout`.
- **Never merges.** "Nothing gets merged until SonarQube passes it" holds because a human merges, and only PRs labeled `gate-passed` are proposed for merging in the report [ns].
- **Free-plan limit:** PR analysis runs only for PRs targeting main [sq-plans]. The crew's PRs target the default branch. See §8 for the OSS plan if the owner keeps a dev → main flow.

### 3.6 Schedule and the overnight loop

```ts
// schedule.ts (shape only)
const schedules = cfg.repos.map(r => ({
  scheduleId: `changelog:${r.repo}`, taskId: "shift", cadence: "daily",
  lastRunAt: state.lastRunAt[r.repo] ?? r.backfillFrom   // ISO, anchored at 00:00 IST
}));
const queue: OmegaDurableTaskDueRunQueuePort = {
  async queueDueTask(plan, { scheduleRunKey }) {          // false = already queued → no duplicates
    return ledger.addShiftIfMissing({ key: scheduleRunKey, repo: repoOf(plan.scheduleId),
      epochId: plan.nextEpochId, dayEnd: plan.dueState.nextRunAt });
  }
};
await runDueOmegaDurableTaskSchedules({ schedules: rotate(schedules), queue, limit: 1 });
```

The API and fields are from [o-sqo] [core-dts]. Unit-test `dueState.nextRunAt` against a pinned clock before relying on it.

**The loop** (`main.ts`):
1. Boot: detect a restart (§5), then finish every unfinished ledger item oldest-first (resume or run).
2. Every `tickMinutes` (default 20):
   1. Plan the schedules with `limit: 1`.
   2. Run any queued shift to completion.
   3. Set `lastRunAt[repo] = shift.dayEnd` only after the shift is done, as the cookbook does [o41] [o-sched].
   4. Write a heartbeat line.
3. At `reportAt` (06:30 IST), queue the morning-report job once per night (§6).
4. A shift longer than the tick simply delays the next tick. The loop is sequential.
5. Omega doesn't call ticks itself, so the container's loop is the "cron" [o-sched].

**Why 6+ hours is real, non-fake work:**
- Omega's daily schedule catches up missed days **one per tick, oldest first** [o41] [o-sched].
- Setting each repo's `backfillFrom` to N days ago makes the crew backfill real history (changelog and release notes for days that never got them) one day per tick, all night.
- When it reaches today, it switches to live mode: the 00:00 IST boundary triggers today's shift.
- Quiet days cost no model call and are logged as quiet.

**Sizing:** at a 20-min tick, 6 h is about 18 ticks. Choose `backfillFrom` so the configured repos hold about 12–18 non-quiet days in total.

**Repos to target** (owner's choice; must be repos they own or forks [ns]):
1. `june-night-shift` itself. It has history since Dec 21, CI and SonarQube.
2. One or two of the owner's other **public** repos with real history.

Each target needs CI and a SonarQube Cloud project for the gate to mean anything. If one has none, the Checker records `no-checks` and the report says so.

---

## 4. LLM choice

**Recommendation: one Anthropic API key, Claude Opus 5.5, for both the Omega agents and Tirion.**
- **Omega:** `model: "anthropic:claude-opus-5-5"`.
  - It's Omega's built-in default Anthropic model [o-builtin].
  - It's in Omega's price table, so spend accounting works [o-prices].
  - Omega sends `thinking: {type: "adaptive"}` with `output_config.effort` when an effort is set [o-modelsrc].
  - Price: $4 / $20 per MTok [anth-pricing].
- **Tirion:**
  - Its Anthropic provider reads the same key from an environment variable named on a Provider profile [t-prov] [t-auto].
  - Or paste the key once in `/setup` inside the dev container. It's stored in `$TIRION_HOME/auth/provider-credentials.json`, mode 0600, on the shared volume [t-prov].
  - Check the exact `service` id for Anthropic with `tirion providers list` (**unverified**: the docs' TOML example shows `openai`).
- **Why this pick:**
  - One key and one bill.
  - Tirion lists Anthropic as a first-class provider [t-prov], and Omega has a built-in route [o-models].
  - It's a strong model for the one step where quality shows: Scribe's writing and Tirion's edits.
  - The owner already builds June on Claude.
- **Rough cost** (estimate, not a quote; measure night 1 from the usage in Tirion's `result-json` and Omega's run usage):
  - Omega agents: about 4 calls per non-quiet shift at about 30k input / 6k output tokens, so roughly $0.24 per shift.
  - Tirion: roughly 100–200k input tokens per run, so roughly $0.5–1.
  - At about 15 shifts that's roughly **$10–20 per night**.
- **Caps:**
  - `maxShiftsPerNight`
  - Tirion `--timeout`
  - `maxFixAttempts: 1`
  - Optionally an Omega `spendBudget`. Fields are documented in Omega's "Run your first agent on a real model" page; not checked here.
- **If cost must go down** (owner's decision): run Scout and Herald on `anthropic:claude-haiku-5-5`, $0.10 / $0.50 for prompts up to 100K tokens [anth-pricing]. Omega has no built-in Haiku 5.5 price, so add a `priceTable` entry if you use a spend budget [o-models].
- **Alternatives:**
  - **Future AGI Developer plan:** $0, with one-time $10 + $10 onboarding credits and 0% gateway markup [fagi-pricing].
    - Omega route: `futureagi:<catalogue-id>` with `AGENTCC_API_KEY`; the gateway is `https://gateway.futureagi.com/v1` [o-models] [o-gw].
    - Tirion could reach it through "Custom OpenAI-compatible" [t-prov].
    - Whether the credits cover gateway models, and the catalogue ids, are **unverified**.
    - It's a nice "both sponsors" story, but $20 may not last 2 nights plus the build.
  - **Ollama (free, local):** supported by both [o-prov] [t-prov]. Expect much weaker edits and slow runs in Docker on a Mac. Not recommended for the judged run.
- **No hackathon credits were announced.** The FAQ says you pay for your own model usage [ns].

---

## 5. The 6-hour unattended run and its log

**Before the run:**
- Mac on AC power with the lid open.
- Run `caffeinate -is` in a Mac terminal (it's macOS's own tool, not node). Tirion notes containers can't keep their host awake [t-platforms].
- Docker Desktop running.
- `docker compose up -d crew` at about 22:00 IST.
- `restart: unless-stopped` restarts the crew after a crash or a Docker daemon restart. A manual stop stays stopped [docker-restart]. Unattended means no `docker` commands until morning.

**`runs/<night>/night-shift.log`** (human-readable, one line per event, IST):
```
22:00:03 system   night shift started · 2 repos · tick 20m · model anthropic:claude-opus-5-5 · tirion 0.5.0.983
22:00:05 system   recovered 0 unfinished shifts
22:00:09 scout    <owner>/june-night-shift · 2026-12-21: 4 PRs merged, 1 release (v0.1.0), CI 6/6 green
22:01:40 scout→scribe  3 user-facing changes, 1 internal, docs affected: README.md, docs/run.md
22:03:12 scribe→tirion brief: CHANGELOG +1 section, docs/run.md (2 edits)
22:07:55 tirion   done in 4m43s · 2 files · $0.61 · session 7f3c… · tests passed
22:08:20 scribe   draft PR #14 updated (commit a1b2c3d, trailer Night-Shift-Shift: …20261221T183000Z)
22:19:02 checker  CI ✓ · SonarCloud Code Analysis ✓ (quality gate passed)
22:19:30 checker  verdict: ready · label night-shift:gate-passed
22:20:01 herald   shift written · 1 post bullet
22:20:01 system   tick · next due shift: <owner>/other-repo · 2026-11-30
…
03:12:41 system   heartbeat
03:13:20 system   process stopped (last heartbeat 03:12:41) · restarted
03:13:21 system   picked up again: other-repo · 2026-12-04 from step 6 of 10 (scout, scribe, scribe_apply not repeated)
…
06:30:00 report   morning report written → runs/2026-12-22/morning-report.md
```

How each kind of line is produced:
- Step lines come from the Omega `onEvent` kinds `workflow.step.started`, `workflow.step.finished`, `workflow.step.failed`, `workflow.step.retrying`, `workflow.checkpointed` and `workflow.finished` [core-dts].
- Heartbeats are written every 5 min, so a gap marks a kill.
- The restart line compares the last heartbeat with boot time.
- "Step k of n" comes from the saved checkpoint's superstep and next node ids [o39].

**Other files:**
- `runs/<night>/events.jsonl`: raw timestamped workflow events, as evidence.
- `runs/<night>/shifts/<key>.json`: per-shift facts, PR URL, gate result, Tirion session id and usage.
- Don't use `OMEGA_TRACE_FILE` as the night log: it keeps everything in memory [o-see].

**In the morning:** commit `runs/<night>/` through a normal PR. The first and last timestamps prove the 6 hours [ns].

---

## 6. Morning report

**Generation:** a small durable workflow (`collect_night` tool → **Herald** agent → `write_report` tool), queued once at 06:30 IST with the same checkpoints and journal.

**Outputs:**
- `runs/<night>/morning-report.md`, which GitHub renders.
- `runs/<night>/posts/x.md` and `posts/linkedin.md` (drafts).
- Optional `morning-report.html` one-pager for the demo.
- Optional: render as a June card. That's June's product surface, so keep it out of the judged path.

**Format:** short, honest and a little fun, as the bonus rewards "clear, useful, honest about what went wrong and fun to read" [ns].

```markdown
# ☕ Night Shift report · Tue 22 Dec 2026 · 22:00 → 06:30 IST
Good morning. The crew worked 8h 30m without you. Here's the handover.

## Shipped overnight
- 14 shifts · 2 repos · 11 days of changelog debt paid off · 3 quiet days skipped
- june-night-shift PR #14 · CHANGELOG +38 lines · docs/run.md fixed · ✅ SonarQube gate passed
- other-repo PR #7 · release notes for v1.4.0 · ✅ passed after 1 Tirion fix (2 code smells in examples/)

## What went wrong (we're not hiding it)
- 03:12 the process died (pull-the-plug drill). 03:13 back, resumed at step 6/10. Finished steps repeated: 0. One in-flight Tirion run redone (same commit, idempotent).
- 04:40 GitHub rate limit, waited 4m.
- other-repo · 2026-12-09: Scribe's JSON was unreadable twice → left for you.

## Needs you (3)
- [ ] Review + merge PR #14 (gate passed)
- [ ] Look at other-repo 2026-12-09 (agent output unreadable)
- [ ] Approve the post drafts below (we never post)

## Drafts, not posted
**X:** shipped v1.4.0 of other-repo: … #buildinpublic
**LinkedIn:** …

## Numbers
Model spend $3.41 (agents) + $9.87 (Tirion) · 31 Tirion minutes · 0 secrets printed
Timeline → runs/2026-12-22/night-shift.log
```

---

## 7. Pull-the-plug test

**Live demo (and the judges' version in the README):**
1. `docker compose up -d crew`, then `tail -f runs/<night>/night-shift.log`.
2. Wait for `scribe→tirion brief …`, so a Tirion run is in flight.
3. `docker compose kill crew` sends SIGKILL, like a crash. The log stops. Show `state/checkpoints/<key>.json`: `next: ["scribe_apply"]`.
4. `docker compose up -d crew`. The log shows `process stopped … restarted` and `picked up again … from step 5 of 10 (scout, scribe not repeated)`.
5. Proof on screen:
   - The PR has one commit for that shift (one trailer).
   - The journal shows the finished tool calls replayed, not rerun.
   - The Scout and Scribe model calls weren't repeated (event log).
   - Tirion's session store shows the redone in-flight run, stated honestly.

**Keyless mode for judges** (`DEMO=1`):
- Scripted Omega models from `@future-agi/omega-core/testing` (`scriptedModel`) [core-dts].
- A local bare git repo fixture instead of GitHub.
- A fake `tirion` script that sleeps 20 s and edits CHANGELOG.md.
- `docker compose run --rm demo` then shows the same kill-and-resume without any keys or accounts.

This matters because the judges "run the pull-the-plug test themselves" for the top finalists [ns].

---

## 8. SonarQube CI (the hackathon repo)

**`sonar-project.properties`** (keys from [sq-params] [sq-scope] [sq-cov] [sq-js] [sq-gha]):
```properties
sonar.organization=<org-key>
sonar.projectKey=<project-key>
sonar.projectName=June Night Shift
sonar.sources=src
sonar.tests=test
sonar.exclusions=coverage/**,runs/**,state/**,dist/**
sonar.sourceEncoding=UTF-8
sonar.typescript.tsconfigPaths=tsconfig.json
sonar.javascript.lcov.reportPaths=coverage/lcov.info
sonar.qualitygate.wait=true
sonar.qualitygate.timeout=300
```

**`.github/workflows/ci.yml`:**
- Base it on the official README Quick Start [scan-action], plus a Node 22 test and coverage step before the scan, as the docs' coverage pattern says [sq-cov].
- Pin the action to v9.0.0 by SHA [scan-rel] [scan-tags].
- `actions/setup-node`'s current major and the coverage command are **unverified**: check them before committing.

```yaml
name: CI
on:
  push: { branches: [main] }
  pull_request: { types: [opened, synchronize, reopened] }
permissions: { contents: read }
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7          # version as in the scan-action README
        with: { fetch-depth: 0 }           # recommended [scan-action]
      - uses: actions/setup-node@<pin>     # node-version: 22  (verify current major)
        with: { node-version: 22, cache: npm }
      - run: npm ci
      - run: npm run test:coverage         # must write coverage/lcov.info
      - name: SonarQube Scan
        uses: SonarSource/sonarqube-scan-action@df8fcbf68e4d0aa897a60b23717c13dec6bfe079 # v9.0.0
        env: { SONAR_TOKEN: "${{ secrets.SONAR_TOKEN }}" }
```

**Gate facts:**
- The event's gate is Sonar way, which you can't weaken [ns-rules]. On new code:
  - A ratings for reliability, security and maintainability;
  - hotspots reviewed;
  - **coverage ≥ 80%**;
  - duplication ≤ 3% [sq-qg].
- Write tests as you build. Use scripted Omega models so tests need no keys [core-dts].
- **The first main analysis shows "Not computed".** Push a second commit to main [sq-qg2].

**Badge and link for the README and the submission:**
- `https://sonarcloud.io/api/project_badges/measure?project=<key>&metric=alert_status`
- `https://sonarcloud.io/summary/new_code?id=<key>`

These are taken from SonarSource READMEs [sonarjs]; the UI path is Information > Badges [sq-badge].

**Plan choice:**
- **Free:** analyzes main and PRs into main only [sq-plans].
- **SonarQube for OSS:** unlimited branch and PR analysis for public OSI-licensed repos [sq-oss] [sq-pricing].
- **Pick OSS when creating the org** if the owner keeps the usual feature → dev → main flow; on Free, PRs into dev wouldn't be analyzed.

---

## 9. Docker

```dockerfile
# Dockerfile (dev + crew share it)
FROM node:22-bookworm-slim                      # same base Omega's own Dockerfile uses [o-dockerfile]
RUN apt-get update && apt-get install -y --no-install-recommends git ca-certificates curl gpg \
 && rm -rf /var/lib/apt/lists/*                 # gpg: Tirion's installer verifies signatures on Linux [t-readme]
# optional: bubblewrap, if `tirion doctor --linux-sandbox` asks for it (unverified in Docker) [t-platforms]
USER node
ENV PATH=/home/node/.local/bin:$PATH TIRION_HOME=/home/node/.tirion
RUN curl -fsSL https://raw.githubusercontent.com/tirioncode/tirion/main/install.sh \
    | sh -s -- --no-app --no-shell-update --version 0.5.0.983   # options from the installer [t-install]
WORKDIR /work
COPY --chown=node package.json package-lock.json ./
RUN npm ci
COPY --chown=node . .
CMD ["node", "src/main.ts"]
```

```yaml
# compose.yaml
services:
  dev:                     # where the owner builds with Tirion (interactive)
    build: .
    command: bash
    stdin_open: true
    tty: true
    env_file: .env
    volumes: [".:/work", "node_modules:/work/node_modules", "tirion-home:/home/node/.tirion"]
  crew:                    # the night shift
    build: .
    restart: unless-stopped
    env_file: .env
    environment: { OMEGA_TELEMETRY: "0" }      # optional opt-out [o-telemetry]
    volumes: ["./runs:/work/runs", "./state:/work/state", "worktrees:/work/.worktrees", "tirion-home:/home/node/.tirion"]
  demo:                    # keyless pull-the-plug demo for judges
    build: .
    environment: { DEMO: "1" }
    command: ["node", "src/demo/run.ts"]
volumes: { node_modules: {}, tirion-home: {}, worktrees: {} }
```

**`.env.example`:**
- `ANTHROPIC_API_KEY=`
- `GITHUB_TOKEN=`
- `SONAR_TOKEN=`
- `TIRION_VORTEX_TOKEN=` (leave empty unless the org has Vortex)

**Git push without leaking the token:** use a credential helper that reads `GITHUB_TOKEN` from the environment. Never write the token into a remote URL or a log.

**Tirion privacy settings** in the shared `TIRION_HOME` user-settings:
- `[traces] uploads_enabled = false`
- optionally `[telemetry] enabled = false`

[t-readme]

---

## 10. Smoke tests (first hour of building; each settles an unverified point)

| # | Command (inside `docker compose run --rm dev`) | Pass means |
|---|---|---|
| 1 | `tirion --version && tirion doctor && tirion doctor --linux-sandbox` | Tirion runs in the container; note the sandbox row [t-platforms] |
| 2 | `echo "say hi" \| tirion --prompt "reply in 3 words" --prompt-permission-mode fail-on-ask --format result-json` | exit 0, JSON with `final_text` [t-auto] |
| 3 | `tirion vortex status; echo $?` | 0 = Vortex usable; 1 = use the MCP path (expected on Free) [t-vortex] [sq-vortex] |
| 4 | One Omega agent call on `anthropic:claude-opus-5-5` | answer returned; no 400 from request params |
| 5 | Unit test: scripted 3-step workflow, SIGKILL the child mid-step, resume from the saved checkpoint | finished steps not rerun (copy cookbook 39's test idea) [o39] |
| 6 | Unit test: `runDueOmegaDurableTaskSchedules` with `lastRunAt` 3 days back, 3 ticks | 3 distinct epochs, oldest first; read `plan.dueState.nextRunAt` [o41] [o-sched] |
| 7 | Tirion MCP tool call under `fail-on-ask` | allowed by your `[permissions]` rule, or refused, then use the brief-only path [t-access] |
| 8 | Coverage tool writes `coverage/lcov.info` with `src/*.ts` paths | SonarQube shows coverage on the first PR |

---

## 11. Manual steps for the owner, in order (things only they can do)

1. **Register on the Night Shift page** with their WeMakeDevs account (each team member) [ns].
2. **Star `future-agi/omega`** on GitHub for the HomeView draw [ns].
3. **Create the public GitHub repo** `june-night-shift` with an Apache-2.0 license and a README [ns-rules].
   - It must be created during the hackathon; today counts [ns-rules].
   - Commit an **empty `sonar-project.properties`** right away [sq-cov].
4. **SonarQube Cloud** [sq-gh] [sq-org] [sq-proj] [sq-auto] [sq-tokens] [sq-gha]:
   1. Sign up with GitHub (EU region by default, permanent).
   2. ✚ Create organization → GitHub → install the **SonarQubeCloud** app on only the target repos → choose **OSS** (or Free; see §8).
   3. ✚ Analyze new project → `june-night-shift` → set the new-code definition.
   4. Administration → Analysis Method → **Automatic Analysis off**.
   5. Check the project shows **Public** [sq-projects].
   6. My account → Access Tokens → Personal Tokens → 90-day token.
   7. Save it as GitHub repo secret `SONAR_TOKEN` and in the local `.env`.
   8. Import the other target repos too, and give them CI or accept `no-checks`.
5. **Anthropic API key** from the Claude Console, into `.env` only. Optionally set a spend limit in the Console.
6. **GitHub token** for the crew: a fine-grained PAT limited to the target repos, with write access to contents and pull requests and read access to metadata.
   - The exact permission names aren't on the REST pages checked: **unverified** [gh-pulls] [gh-checks].
   - Expiry: 7–30 days. Into `.env` only.
7. **Docker Desktop** running. `docker compose build`, then smoke tests 1–3 (§10).
8. **Set up Tirion once in the dev container:** `docker compose run --rm dev tirion`, then:
   - `/setup`: provider Anthropic, key, model Claude Opus 5.5;
   - decline session traces;
   - `/config mcp-servers` → Add SonarQube [t-mcp];
   - try `/config vortex`; it's expected to be unavailable on Free [sq-vortex].
   - Ask in the WeMakeDevs Discord or Tirion Discussions whether hackathon orgs get Vortex [ns].
9. **Build the project with Tirion** from this plan, in the dev container, committing as they go:
   - Record Tirion sessions that show SonarQube issues found and fixed; that footage is the demo's Tirion section [ns].
   - List any other AI tools used in the README [ns].
10. **Push, let CI run, and push a second commit**, so the gate is computed [sq-qg2]. Add the badge to the README.
11. **Fill `config/nightshift.json`**: repos, `backfillFrom`, `tickMinutes`, `reportAt`.
12. **Night 1 (Dec 21→22, insurance run):** Mac on AC power, `caffeinate -is`, `docker compose up -d crew` at about 22:00 IST, then **don't touch it** for 6+ hours [ns].
13. **Morning of Dec 22:**
    - Read the report.
    - Commit `runs/<night>/` through a PR.
    - Merge or close the crew's PRs.
    - Fix what broke.
14. **Night 2 (Dec 22→23)** is the official run if night 1 had problems; keep both logs.
15. **Dec 23:**
    - Record the demo (≤3 min, §12) and upload it as a public or unlisted video.
    - Fill in the feedback form.
    - Optionally post on X and LinkedIn (by hand) tagging @SonarSource, @FutureAGI_ and @WeMakeDevs [ns].
    - **Submit** on the WeMakeDevs project page: repo, SonarQube project link, run log link (`runs/<night>/night-shift.log` on GitHub), video, feedback form, post links [ns] [ns-sched].
    - Target 20:00 IST, well before 23:59.

---

## 12. Demo script (2:50)

| Time | Screen | Voice-over |
|---|---|---|
| 0:00–0:12 | Morning report open on GitHub | "Building in public means mornings lost to changelogs and docs. June Night Shift does that overnight." |
| 0:12–0:45 | Dev container, Tirion TUI: prompt "add the checker gate step…" → edits → SonarQube rows/MCP issue lookup → fixes a flagged issue → `npm test` green. Cut to SonarQube Cloud: gate **Passed** on main + badge | "I built it with Tirion. SonarQube checked every change; here's an issue it caught and Tirion fixed." |
| 0:45–1:25 | `tail -f runs/…/night-shift.log`: scout → scribe → tirion → checker → herald; cut to the draft PR (CHANGELOG + docs diff, `SonarCloud Code Analysis` ✓, label `gate-passed`) | "Four Omega agents with one job each. Every file change goes through Tirion, and nothing is marked ready until the SonarQube gate passes. The crew never merges or posts." |
| 1:25–2:10 | Pull the plug: `docker compose kill crew` mid-Tirion → log stops → `cat state/checkpoints/…` (next: scribe_apply) → `docker compose up -d crew` → "picked up again from step 5 of 10" → PR still has one commit for that shift | "Omega checkpoints every step. Kill it mid-job and it resumes where it stopped; finished work isn't repeated." |
| 2:10–2:35 | Morning report: shipped / what went wrong / needs you / drafts (not posted) | "A short, honest handover, including what broke." |
| 2:35–2:50 | Log head and tail: 22:00 → 06:30, `runs/` on GitHub | "Eight and a half unattended hours, all in this log. Built with Tirion, running on Omega." |

---

## 13. Timeline (IST)

- **Mon Dec 21 (today):**
  - Steps 1–8.
  - Tirion builds the MVP: config, ledger, schedule, shift workflow with scripted-model tests, checkpoint saver + journal, the GitHub tools, the Tirion tool, the night log.
  - **Start night 1 even if the Checker is basic.** A real 6-hour log is the hardest deliverable to redo.
- **Tue Dec 22:**
  - Harden from night 1's report.
  - Add the Checker fix loop, the morning workflow, keyless demo mode and coverage.
  - Gate green on main.
  - Night 2.
- **Wed Dec 23:**
  - Morning report from night 2.
  - Record the demo, README polish, feedback form, posts.
  - Submit by about 20:00.

---

## 14. Risks and fallbacks

| Risk | Fallback |
|---|---|
| Vortex unavailable on Free [sq-vortex] | Hosted SonarQube MCP in Tirion [t-mcp] plus the CI gate read by the Checker. Say so plainly in the README. |
| Tirion's shell sandbox or background service misbehaves in Docker (unverified) | `tirion doctor --linux-sandbox`; try installing bubblewrap; ask in Tirion Discussions [ns]; if still blocked, run the Tirion step with `--access` Workspace and the allowlist guard |
| `fail-on-ask` refuses something Tirion needs | Add precise `[permissions] allow` rules [t-access]; never use Full access in the crew |
| Coverage below 80% on new code | Tests with scripted models from day 1; keep GitHub and Tirion behind small interfaces that are easy to fake |
| First gate "Not computed" | Second push to main [sq-qg2] |
| Mac sleeps or Docker Desktop restarts | `caffeinate -is`, AC power; `restart: unless-stopped` recovers after daemon restarts [docker-restart]; resume handles the rest |
| API drift between `main` docs and npm 1.8.3 | Code against the installed `.d.ts` [core-dts]; pin 1.8.3 |
| Model cost overrun | `maxShiftsPerNight`, Tirion `--timeout`, quiet-day skip, optional Haiku 5.5 for Scout and Herald |
| GitHub rate limits | Conditional requests, backoff, logged honestly |
