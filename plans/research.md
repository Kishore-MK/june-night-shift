# June Night Shift: research facts (with sources)

Checked 2026-12-21. Sources were read from official sites, the npm registry, and the source code:
- Omega was cloned and fast-forwarded to commit `6c73790f` (2026-12-21, tag `v1.9.0-14`).
- The `@future-agi/omega-core@1.8.3` npm tarball was downloaded and its `.d.ts` files were read. None of its code was run.

Every claim has a link, in the form `[ref]`. Link targets are listed at the end. "Unverified" means I found no documentation for it.

---

## 0. Things that change the plan (read first)

1. **Vortex is not on the Free SonarQube Cloud plan.**
   - Vortex is the integration behind Tirion's `/config vortex` checks.
   - Sonar's docs say Vortex "requires a separate subscription to your SonarQube Cloud Enterprise plan or annual Team plan" [sq-vortex].
   - Tirion says: "Your SonarQube Cloud organization or SonarQube Server must offer Vortex. Where it does not, your prompts go ahead without it" [t-vortex].
   - The hackathon page tells everyone to run `/config vortex` [ns]. Whether Sonar turns Vortex on for hackathon orgs is **unverified**. Ask in Discord or Tirion Discussions.
   - What works on Free without Vortex:
     - Tirion's SonarQube MCP tools: "Add SonarQube" in `/config mcp-servers` adds Sonar's hosted server [t-mcp] [t-vortex].
     - The hosted MCP server is included in the Free plan [sq-plans].
     - The CI quality gate (§3).
2. **The Omega CLI worker can't run your tool code.**
   - "A tool declared in `omega.capabilities.json` registers as a stub" [o41].
   - It serves only `echo`, a chat-completions endpoint, or Anthropic [o41].
   - So `omega durable-task due-run` + `omega worker` (cookbook 41's CLI path) can't drive a crew that calls GitHub and Tirion. Use the TypeScript API in your own process instead: `runDueOmegaDurableTaskSchedules` + `AgentWorkflowRunner` [o-sched] [o39].
3. **`omega workflow run` saves a run only when it returns**, so a process killed mid-run leaves nothing to resume. Crash safety needs your own checkpoint saver, as in cookbook 39 [o39].
4. **Omega never calls the tick on a clock.** "cron, a systemd timer or your platform's scheduler does" [o-sched]. Our container runs its own loop.
5. **The npm `latest` is 1.8.3**, published 2026-12-20, but git has a `v1.9.0` tag [npm-core] [git].
   - The `main`-branch docs say v1.8.2 [o-install].
   - Pin `1.8.3`. Check every API you use against the installed `.d.ts`, not against `main`.
6. **No hackathon model credits were announced.**
   - The FAQ says: "You pay for your own AI model usage, or you can run a free local model with Ollama or LM Studio" [ns].
   - Future AGI's own pricing page lists a $0 Developer plan with "10 ($10) signup + 10 ($10) card verify" one-time onboarding credits, which aren't tied to the hackathon. Its AI Gateway has 0% markup [fagi-pricing].
   - Whether those credits pay for Gateway model calls from Omega is **unverified**.

---

## 1. The hackathon (WeMakeDevs Night Shift)

**Theme:** "pick a boring developer chore, and build AI agents that do it overnight without you" [ns].

**Dates:** hacking runs Thu Dec 17 12:01 AM IST to Wed Dec 23 11:59 PM IST. Winners are announced in early January 2027 [ns-sched].

**Rules** [ns-rules]:
1. Teams of 1–4.
2. Your code, agents and SonarQube project must be created during the hackathon.
3. Build it with Tirion; the agents run on Omega.
4. The repo must be public, with an open-source license and a README, and no committed secrets.
5. "Your main branch must pass the event's SonarQube quality gate, and you can't change or weaken that gate".
6. At least 6 unattended hours, with a log.
7. The video is 3 minutes or less and shows Tirion, the agents and the pull-the-plug test. Fill in the feedback form.
8. No employer code.
9. "Faked logs, staged demos or recycled projects mean disqualification."

**What to submit** [ns]:
1. A public repo started during the hackathon, with a README on what the agents do and how to run them.
2. Your SonarQube Cloud project link, with the gate passing on main.
3. A run log showing at least 6 unattended hours.
4. A demo of 3 minutes or less showing:
   - Tirion building with SonarQube checks;
   - the agents at work;
   - the pull-the-plug test.
5. The feedback form on Tirion and Omega.

**Where it goes:** "Add your repo, SonarQube project link, demo video and feedback form on the WeMakeDevs project page, plus your X and LinkedIn post links" [ns]. The schedule tab also lists the "6-hour run log" as due [ns-sched]. The form's exact field names sit behind login: **unverified**.

**Unattended:** "Start your agents and don't touch them for at least 6 hours in a row … If your agents stop to ask you something, that's fine, but answering them counts as touching them." Save the log in `runs/` [ns].

**Pull-the-plug test:** stop the program mid-job, start it again, and it must continue "from their last saved step without redoing work they already finished". The judges run it themselves for the top finalists [ns].

**Scoring (100 points)** [ns]:

| Points | What | Judged by |
|---|---|---|
| 25 | Tirion + SonarQube: Tirion central to the build, SonarQube issues found and fixed where you can see it, gate passing "on real code, not on a nearly empty repo" | Sonar |
| 25 | Omega: "Agents with clear roles that hand work to each other, progress saved properly with no finished work repeated after a restart, and a long unattended run with a readable log" | Future AGI |
| 20 | The two tools working together (Good / Better / Best) | both |
| 20 | "Would a real team leave this running?" | WeMakeDevs |
| 10 | Demo | WeMakeDevs |

Ties go to the higher "work together" score [ns].

**Good / Better / Best** [ns]:
- Better: your Omega agents read SonarQube results and act on them.
- Best: "Your Omega agents hand every code change to Tirion, and nothing gets merged until SonarQube passes it."
- The page's tip: "`tirion --prompt` … Recipe 52 in Omega's cookbook shows how to run a coding agent as a worker."
- "Docs drift fixer" is one of the listed ideas.

**Morning report bonus** (AirPods 5) [ns]:
- Ideas: a Slack/Discord message, an email digest, a one-page dashboard, a voice note, a comic strip.
- "Keep it short and honest. A report that admits what went wrong beats one that only shows the wins."
- Judged as "clear, useful, honest about what went wrong and fun to read."

**Other prizes** [ns]:
- Social post bonus (Keychron keyboard): post on both X and LinkedIn, mention Night Shift, and tag @SonarSource, @FutureAGI_ and @WeMakeDevs (the LinkedIn company pages for Sonar, Future AGI and WeMakeDevs). Add both links when you submit.
- Omega star draw (Apple HomeView): star Omega before submissions close.

**Starter prompt** [ns]: install `@future-agi/omega-core`, `@future-agi/omega-sdk` and `@future-agi/omega-memory`, "never install anything from the @omega scope". Use cookbook 39 and 41 as references, save progress to disk, and write a timestamped log to `runs/`.

---

## 2. Omega (Future AGI)

### 2.1 Packages and versions

Registry data as of 2026-12-21 [npm-core] [npm-sdk] [npm-mem] [npm-cli]:

| Package | latest | engines | Notes |
|---|---|---|---|
| `@future-agi/omega-core` | 1.8.3 (2026-12-20) | node >=22.18.0 | depends on `@future-agi/omega-memory@1.8.3`; Apache-2.0 |
| `@future-agi/omega-sdk` | 1.8.3 | node >=22.18.0 | depends on omega-core and omega-studio-protocol 1.8.3; peer `react >=18` |
| `@future-agi/omega-memory` | 1.8.3 | node >=22.18.0 | no dependencies |
| `@future-agi/omega` (CLI) | 1.8.3 | node >=22.18.0 | bin `omega`; optional `playwright` |

- **Scope names:** "`@omega/` names are workspace-only, not npm package names" [o-install]. Recipes import `@omega/core` because they run inside the checkout. In your own project use `@future-agi/omega-core`, the same exports [o-install] [core-dts].
- **Node:** Node 22.18 or later is needed. SQLite stores use `node:sqlite`, and TypeScript loads through type stripping [o-install].
- **Container image:** a prebuilt image exists: `ghcr.io/future-agi/omega-server:1.8.2` [o-install].
- **Exports checked in the 1.8.3 root `index.d.ts`** [core-dts]:
  - `defineWorkflow`, `inputStep`, `toolStep`, `agentStep`, `decisionStep`, `outputStep`, `workflowEdge`, `AgentWorkflowRunner` (with `resume`)
  - `FileOmegaDurableTaskJournalStore`, `runDueOmegaDurableTaskSchedules`, `SqliteDurableRunStore`, `DurableRunWorker`
  - `FileWorkflowRunStore`, `SqliteWorkflowRunStore`, `defineCrew`, `defineTeam`, `createOmega`, `createProviderFromModel`, `tool`
  - `createWorkQueue`
  - `./testing` (`liveOrScripted`, `scriptedModel`)

### 2.2 Agents, roles and handoffs

- **An agent** is a spec: `agent({ id, name, instructions, model, tools: [] })` [o-crew] [o-handoff].
  - `AgentSpec` also has `handoffs`, `reasoningEffort`, `temperature`, `memory`, `guardrails` and more [core-dts].
  - In an app with more than one agent, an agent with no `tools` key is offered none [o-handoff].
- **There are four ways to combine agents:**
  - **Handoff:** the model passes the conversation with `omega_handoff`, to targets in its `handoffs` list only [o-handoff].
  - **Team:** `defineTeam({ name, agents, handoff: "previous" | "input-and-previous" | "transcript" })` returns a workflow graph in which each agent gets the previous answer. "Because a team is a workflow, everything in Workflows applies, from `onEvent` streaming to checkpoints." Team agents see earlier answers, not tool results [o-handoff].
  - **Crew:** `defineCrew` is an ordered task list with `context`, `outputSchema` and `guardrail`. It "keeps no resume state of its own and does not route handoffs", so it alone can't pass the pull-the-plug test [o-crew].
  - **Workflow:** `defineWorkflow({ id, steps, edges? })`. With no `edges`, the steps run in order, one per superstep.
    - Templates read `{{input.x}}` and `{{nodes.<id>.content.x}}`.
    - Edges can carry conditions (`equals`, `exists`, `truthy`, `gt`…), plus `fallback` and `error` edges [o39] [o-wf].
- **Coding-agent CLIs as workers (recipe 52):**
  - Build a profile with `createShellSubagentProfile({ command, args, env, timeoutMs })`. The task is written to stdin [o52] [o-cli-agents].
  - `CommandSubagentRunner` runs it once. `SubagentSupervisor` with `FileSubagentSessionStore` runs it as durable sessions you can cancel and replay. Sessions end `succeeded` / `failed` / `timed_out` / `cancelled` [o52] [o-cli-agents].
  - `LocalSandbox({ root, inheritEnv: false, secretEnv: [...] })` passes only PATH, HOME, temp variables and the named secrets [o-cli-agents].
  - Omega can't enforce `allowedTools` on a foreign CLI [o52].
- **Tool steps vs agent steps:** an agent step with `tools: []` runs under a strict allowlist and can't call the workflow's tools. Without a `tools` key, the run's only agent is offered every tool in the registry [o39].

### 2.3 Durable execution

Omega has six mechanisms [o-dur]:
1. Workflow checkpoints
2. Durable runs
3. The runtime tool journal
4. Journaled epochs and sagas
5. The work queue
6. Governed processes

**Workflow checkpoints (cookbook 39)** [o39] [o-wfx]:
- **When they're taken:** after every superstep (`after_superstep`), and on `waiting`, `failed` and `finished`.
- **What they hold:** completed, scheduled and next node ids, plus `state` (the input and every finished step's output).
- **Where they go:** the runner writes none of them to disk. You save them from `onEvent` (the `workflow.checkpointed` event), which the runner awaits before the next superstep, so a synchronous saver is write-through. Write a temp file and rename it, so a kill mid-write keeps the previous checkpoint.
- **Resume:** `runner.resume(workflow, { input }, { checkpoint })`.
  - It checks that every step and edge the checkpoint names still exists. A graph fingerprint mismatch throws `WorkflowGraphChangedError` unless `allowGraphChange` [o-wfx].
  - It never runs a finished step again.
  - From a `failed` checkpoint, it reruns the steps that started and did not finish.
  - A resume is a new run id.
- **Limits** [o39]:
  - "The step that was running when the process died runs again on resume … Give external calls an idempotency key."
  - Steps in one superstep are checkpointed together.
  - "You own the storage."
  - Resume needs the same tools and models.
  - Checkpoints are plain text.
- **Cookbook 39's demo:** SIGKILL during `book_courier`; on resume, `check_stock` and `charge_card` don't rerun and `book_courier` runs twice under one idempotency key [o39].
- **Warning without a journal:** with no tool journal, stderr prints `[OMEGA_WORKFLOW_TOOL_JOURNAL_ABSENT] … tool calls re-run on resume` [o39] [o-wfx].

**Runtime tool journal** [o-dur] [o-rt]:
- **What it does:** records each tool call before it runs and marks it done after. The key is tool name + args + repeat count, the run's `runId`, and `orgId` / `userId` / `workspaceId` / `sessionId`. A succeeded call is replayed, not rerun.
- **Store:** `FileOmegaDurableTaskJournalStore(filePath)` for real runs, `InMemory…` for tests [o-rt].
- **Options:** a runner takes `journal: { store, runId }` [core-dts], or set a process default with `setDefaultToolJournal` or `OMEGA_TOOL_JOURNAL_DIR` [o-rt].
- **Workflow tool nodes on resume** [o-dro]:

  | Journal holds | Resume does |
  |---|---|
  | `succeeded` | Returns the stored result |
  | `started` / `failed`, tool not read-only or idempotent | Fails the node with "external effect is indeterminate" |
  | `started` / `failed`, tool read-only or `idempotent: true` | Runs it again |

- **Declaring a tool safe to rerun:** set it in `annotations: { readOnly, idempotent }` [core-dts] [o-tools].
- **Model turns:** the journal "does not cache prior model completions". Resuming from a workflow checkpoint avoids paying for answered turns again [o-rt].
- **Concurrency:** two concurrent deliveries of one `runId` fail fast with `OMEGA_RUN_IN_PROGRESS` [o-rt].
- **Not exactly-once:** "a worker can die after a payment succeeds but before its tool journal records success. Make side effects idempotent" [o-dur].

**Schedules (cookbook 41 and the TS how-to)** [o41] [o-sched] [o-sqo]:
- **Schedule shape:** `{ scheduleId, taskId, cadence: "daily"|"hourly"|"weekly"|"interval" (+intervalMs), lastRunAt }`. Without a cadence the schedule is `manual` and never due.
- **Planning:** `runDueOmegaDurableTaskSchedules({ schedules, queue, now, force?, limit? })` plans each schedule and hands due plans to a **queue port**, `queueDueTask(plan, { scheduleRunKey })`, which returns `false` if the key was already queued [o-sqo] [core-dts].
- **Keys:** `scheduleRunKey` is `<scheduleId>::<taskId>::<nextEpochId>`. The plan carries `nextEpochId` and `dueState { lastRunAt, nextRunAt, … }` [core-dts].
- **Epoch ids** are named after the due time, so a repeated or late firing names the same epoch [o41].
- **Catch-up:** "A `lastRunAt` in the past is caught up one night per tick, oldest first, and each of those nights is a full agent run" [o41]. "After downtime, each tick runs one missed night" [o-sched].
- **Nothing advances `lastRunAt` for you.** Move it to the run's due time after the drain [o-sched].
- **Daily** is a fixed 24 h from `lastRunAt`, in UTC, with no cron expressions [o-sched].
- **Recommended tick:** every 15 min, with `flock -n` [o-sched].

**Durable runs and the work queue:**
- `DurableRunController` / `DurableRunWorker` with `SqliteDurableRunStore` queue whole agent runs, not workflows.
- A `running` run is recovered only by a worker with `recoverStaleAfterMs` [o-sched] [o-dur].
- `createWorkQueue` provides leases (30 s default), attempts (3) and dead-lettering, with file, SQLite or Postgres event stores [o-dur] [o-sqo].

### 2.4 Logs and run history

- **`OMEGA_TRACE_FILE`** writes trace events to a JSON file [o-see] [o-obs].
  - The sink "keeps every event of the file in memory … so keep it for debugging, not as a feed" [o-see].
  - The trace records checkpoint ids and lists, "not the full state" [o-wfx].
- **Workflow `onEvent` kinds:** `workflow.started`, `workflow.superstep.started`, `workflow.step.started`, `workflow.step.finished`, `workflow.step.failed`, `workflow.step.retrying`, `workflow.step.waiting`, `workflow.checkpointed`, `workflow.waiting`, `workflow.finished`, `workflow.failed` [core-dts]. This is the hook for a human-readable `runs/` log.
- **Run stores:** `FileWorkflowRunStore` (one JSON file, cross-process lock), `SqliteWorkflowRunStore`, `MongoWorkflowRunStore`. A whole run is saved after it returns [o-wfx].
- **OTLP export:** via `OTEL_EXPORTER_OTLP_ENDPOINT` [o-obs].
- **Future AGI tracing:**
  - It attaches automatically when `FI_API_KEY` / `FI_SECRET_KEY` are set; "With neither set, trace content and both keys go to Future AGI cloud" [o-install].
  - `OMEGA_FI_TRACING=off` disables the auto-attach; `OMEGA_TRACE_EXPORT_MODE=off` disables automatic export [o-obs].
- **Telemetry is on by default.** `OMEGA_TELEMETRY=0` or `DO_NOT_TRACK=1` turns it off [o-telemetry].
- **A readable 6-hour log is up to you.** Nothing ships one, so build it from `onEvent` plus your own heartbeat lines (the hackathon prompt asks for "a timestamped log of every step to a runs/ folder" [ns]).

### 2.5 Storage

- **No database server is required.** File stores (JSON) and SQLite (`node:sqlite`, built into Node ≥22.13 and unflagged) cover checkpoints, the journal, run stores and the work queue [o-install] [o-wfx] [o-rt].
- **Optional backends:** Postgres for the work-queue event store and long-term memory; MongoDB for workflow runs [o-sqo] [o-wfx].
- **Encryption:** SQLite and file run stores keep inputs and outputs unencrypted [o-dur] [o39].

### 2.6 LLM providers

- **Model strings:** a model is `<vendor>:<model>`, and `createProviderFromModel(spec)` builds the provider [o-prov].
- **Built-in routes and key variables** [o-prov] [o-models]:
  - `openai:` (`OPENAI_API_KEY`)
  - `anthropic:` (`ANTHROPIC_API_KEY`)
  - `google:` (`GEMINI_API_KEY`)
  - `groq:`, `openrouter:`, `xai:`, `deepseek:`, `mistral:`
  - `vertex:`, `bedrock:`, `azure:`, `ollama:`
  - models.dev vendors
  - `futureagi:<catalogue-id>` (Future AGI Gateway, `AGENTCC_API_KEY`)
- **OpenAI-compatible endpoints:** yes.
  - `chatCompletionsModel({ baseUrl, model, apiKey? })` covers Ollama, LM Studio, vLLM, llama.cpp, LiteLLM or any hosted Chat Completions API [o04].
  - In recipes, `openai-compatible:<model>` with `OMEGA_LIVE_BASE_URL` [o-prov].
  - Different agents can use different vendors [o-prov].
- **Future AGI Gateway:**
  - Default URL `https://gateway.futureagi.com/v1` [o-gw].
  - A `futureagi:` spec always goes through the gateway [o-anth].
  - The TUI has `/credits` for "live Future AGI Gateway credit balance … and top-up URL" [o-slash].
- **Claude support:**
  - The Omega CLI's built-in Anthropic default model is `claude-opus-5-5` [o-builtin].
  - Its price table has `claude-opus-5-5` at $4 in / $20 out and `claude-sonnet-5-5` at $2 / $10 per MTok [o-prices]. Anthropic's own price page matches.
  - Claude Haiku 5.5 is $0.10 / $0.50 for prompts up to 100K tokens [anth-pricing].
  - Haiku 5.5 is not in Omega's built-in price table [o-prices], so a spend budget needs a `priceTable` entry [o-models].
  - Omega sends `anthropic-version: 2023-06-01` and uses `thinking: {type:"adaptive"}` with `output_config.effort` when an effort is set [o-modelsrc].
- **OpenAI gotcha:** the OpenAI provider turns on the **priority service tier** by default ("Billed at OpenAI's priority rate … Turn off: `providerDefaults: { serviceTier: false }`") [o-see].
- **Hackathon credits:** none announced (§0.6).

---

## 3. SonarQube Cloud (public GitHub repo)

**Plans** [sq-plans]:
- **Free:**
  - Unlimited public projects; private code up to 50k LOC.
  - At most 5 members.
  - Branch analysis of **main only**; PR analysis only for PRs targeting main.
  - No custom gates or Scoped Organization Tokens.
  - Includes the hosted MCP server.
- **SonarQube for OSS:** unlimited public repos with branch and PR analysis, chosen when you create the org [sq-oss].
- **Pricing page:** "OSS maintainers: Free forever. Public, OSI-licensed repos…" [sq-pricing].

**Setup steps:**
1. Sign up with GitHub. New accounts go to the EU region, and the region can't be changed [sq-gh].
2. Choose ✚ > Create new organization > GitHub. Install the **SonarQubeCloud** GitHub app, not the legacy "SonarCloud" app, and choose Free or OSS [sq-org].
3. Commit an empty `sonar-project.properties` **before** importing, so the project starts in CI mode [sq-cov].
4. Choose ✚ > Analyze new project and set the new-code definition (Previous version, or Number of days: default 30, max 90) [sq-proj] [sq-newcode].
5. Turn Automatic Analysis **off** under Administration > Analysis Method. If it stays on, CI analyses fail [sq-auto].
   - Automatic Analysis gives no coverage [sq-auto], so the Sonar way coverage condition can't be met.
6. Create a token under My account > Access Tokens > Personal Tokens. On Free this is a **personal** token, with expiry 7/30/60/90 days or up to 1 year [sq-tokens] [sq-gha].
7. Add it as the GitHub repo secret `SONAR_TOKEN` [scan-action].
8. Check that the project shows **Public**. The docs contradict each other on the default visibility [sq-projects].

**GitHub Action:**
- **Name:** `SonarSource/sonarqube-scan-action`. The latest is **v9.0.0** (2026-12-16) at commit `df8fcbf68e4d0aa897a60b23717c13dec6bfe079` [scan-rel] [scan-tags].
- **Pinning:** by SHA or tag; both are allowed [scan-action].
- **Environment:** `SONAR_TOKEN` is required, and `SONAR_HOST_URL` is "not needed for SonarQube Cloud" [scan-action].
- **Clone depth:** `fetch-depth: 0` is recommended [scan-action].
- **Official minimal example:** the README Quick Start [scan-action] (copied in plan.md §8).

**`sonar-project.properties` for TS** [sq-params] [sq-scope] [sq-cov] [sq-js]:
- **Required:** `sonar.organization` and `sonar.projectKey`.
- **Scope:** `sonar.sources` and `sonar.tests` take plain paths, no wildcards. A file can't be both a source and a test.
- **Coverage:** `sonar.javascript.lcov.reportPaths`. The `typescript` variant is deprecated.
- **Other keys:** `sonar.typescript.tsconfigPaths`, `sonar.sourceEncoding=UTF-8`.
- **Gate wait:** `sonar.qualitygate.wait=true` (timeout default 300 s) fails the step on a red gate [sq-gha].

**Quality gate:**
- **Sonar way** (read-only) checks new code: Reliability, Security and Maintainability all rated A; 100% of hotspots reviewed; coverage ≥ 80%; duplication ≤ 3%. Coverage and duplication are ignored under 20 new lines [sq-qg].
- **Where the status shows:** PR decoration and a GitHub check named `SonarCloud Code Analysis` [sq-ghint] [sq-ghissues].
- **First-analysis gotcha:** after the first main analysis the gate shows **Not computed**. It is computed from the second analysis on [sq-qg2] [sq-first].
- **Unverified:** whether `qualitygate.wait=true` fails on that first "Not computed" run.

**Badge and link** (taken from SonarSource READMEs, not the docs) [sonarjs]:
- Badge: `https://sonarcloud.io/api/project_badges/measure?project=<key>&metric=alert_status`. It works without a token for public projects.
- Link: `https://sonarcloud.io/summary/new_code?id=<key>`.
- The UI path is Project > Information > Badges [sq-badge].
- The EU host is `sonarcloud.io` [sq-region].

**Hosted SonarQube MCP server:** `https://api.sonarcloud.io/mcp`, with OAuth or a Bearer user token, and toolsets including `quality-gates` and `issues` [sq-mcp].
- Vortex does **not** work through the hosted MCP server [sq-vortex-pre].

---

## 4. Tirion (Sonar)

- **What it is:** "a free coding agent for your desktop and terminal … use your own model provider, whose usual charges apply, or a local model" [t-readme].
  - It is proprietary SonarSource software, "made available free of charge as a Preview Offering" [t-readme].
  - The hackathon page says "Free while in beta" [ns].
  - "Get Tirion" (`fandf.co/4fYVui1`) redirects (302) to `https://www.tirioncode.com/` [fandf].
- **Install:** `curl -fsSL https://raw.githubusercontent.com/tirioncode/tirion/main/install.sh | sh` [t-readme].
  - It is **not an npm package**: `registry.npmjs.org/tirion` returns 404 [npm-tirion].
  - Installer options: `--no-app` (CLI only), `--version X`, `--no-shell-update`, and `TIRION_INSTALL_DIR` (default `~/.local/bin`) [t-install].
  - On Linux the installer verifies signatures with `gpg`/`gpgv`. "Where Tirion Desktop can't run, such as on Linux without a graphical session, the installer … installs Tirion CLI alone" [t-readme].
- **Linux and Docker:**
  - Static CLI builds for `x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl` "run on Alpine and on glibc distributions" [t-platforms].
  - The latest release is `v0.5.0.983` (2026-12-16) and ships both musl tarballs [t-rel].
  - The shell sandbox is `linux-bwrap` if bubblewrap works, else `linux-direct-syscalls`. `tirion doctor --linux-sandbox` reports what the kernel offers [t-platforms].
  - "WSL, containers and virtual machines can't keep their host awake" [t-platforms].
  - **Running in Docker specifically is not documented:** unverified, smoke-test it.
- **Headless:** `--prompt` / `-p` "runs one prompt without opening an interactive session". Piped stdin is added to the prompt. stdout carries the answer alone; progress and cost go to stderr [t-auto].
  - **Flags** [t-auto]:
    - `-p` (repeatable)
    - `--prompt @path`
    - `-o`
    - `--cd`
    - `--access` (Manual / Workspace / Auto / Full access) [t-access]
    - `--mode ask`
    - `--timeout <s>`
    - `--allow-network`
    - `--prompt-permission-mode fail-on-ask`
    - `--format result-json|jsonl`
    - `--resume <session_id>`
  - **Approvals with no one to answer:** by default a request that would ask is allowed once and printed as `permission:`. With `fail-on-ask`, every such request is refused and the run exits 1 [t-auto].
  - **Exit codes:** 0 ok; 1 stopped or failed; 2 malformed; 3 unknown name; 75 provider connection lost ("running it again is safe"); 130/143 signal or timeout [t-auto].
  - **`result-json` fields:** `final_text`, `outcome`, `session_id`, `usage` [t-auto].
  - **macOS `/tmp` gotcha** (doesn't apply in Linux): paths under `/tmp` cause `permission_fail` [t-auto].
- **Auth in CI or headless:**
  - "A CI job has no saved sign-in, so give it the key in an environment variable." Name the variable on a Provider profile in `$TIRION_HOME/config/user-settings.toml` (or `TIRION_SETTINGS_PATH`) [t-auto] [t-prov].
  - Example profile [t-prov]: `[provider_profiles.openai] service = "openai"`, `authentication = { primary = { source = "environment", name = "TIRION_OPENAI_KEY" } }`.
  - A key pasted in setup is stored in `$TIRION_HOME/auth/provider-credentials.json` (0600) [t-prov].
  - Shell commands: `tirion auth login --setup`, `tirion providers list`, `tirion auth set anthropic`, `tirion auth status` [t-prov].
- **Models:** Tirion runs on the provider you choose. Setup lists 31 services [t-prov]:
  - API keys: OpenAI, Anthropic, Gemini, xAI, Mistral, DeepSeek…
  - Subscriptions: ChatGPT, Claude plan, Copilot…
  - Gateways: OpenRouter, Custom OpenAI-compatible…
  - Local: Ollama, LM Studio…
  - Tirion has no default model of its own. Vortex's demo clip shows "Claude Sonnet 5.5" [t-vortex].
  - Whether subscription sign-ins (Claude/ChatGPT plan) work headless in a container is **unverified**.
- **SonarQube integration:**
  - **Vortex** checks in three phases [t-vortex]:
    - Guide: coding guidelines and a dependency check.
    - Verify: analysis of the changed files.
    - Solve: the agent fixes the issues it introduced.
  - Setup is `/config vortex`, then sign in by browser, token or SonarQube CLI import.
  - **Vortex in CI** reads `TIRION_VORTEX_TOKEN`, `TIRION_VORTEX_CLOUD` (eu/us), `TIRION_VORTEX_ORGANIZATION` and `TIRION_VORTEX_PROJECT`. `tirion vortex status` exits 1 when not ready. You can also run `printf '%s' "$SONAR_TOKEN" | tirion vortex setup --cloud eu --organization … --project …` [t-vortex].
  - **Paid only:** Vortex needs a paid Sonar subscription (§0.1).
  - **SonarQube's own tools** (issues, quality gates) come through Sonar's hosted MCP server; "Add SonarQube" in `/config mcp-servers` [t-vortex] [t-mcp].
  - `/review` runs the same analysis on a change [t-vortex].
  - `tirion ci status`, `tirion ci failures` and `tirion pr watch` read CI [t-auto].
- **Privacy** [t-readme]:
  - Usage telemetry is on by default: `[telemetry] enabled = false` turns it off.
  - Session traces are off until approved: `[traces] uploads_enabled = false`.
  - Tirion masks secrets before anything reaches a model [t-intro].
- **Access levels:**
  - Manual / Workspace (the default) / Auto / Full access. Workspace allows edit, shell, git and build/test in the workspace; other network use, MCP tools and destructive commands ask [t-access].
  - Rules go under `[permissions] allow/ask/deny` [t-access].

---

## 5. Docker facts used by the plan

- **`restart: unless-stopped`:**
  - Like `always`, except a container stopped manually stays stopped. After a manual stop, "the restart policy is ignored until the Docker daemon restarts or the container is manually restarted."
  - "Starting successfully" means up for 10 s [docker-restart].
  - `docker kill` isn't covered by the page: **unverified**.
- **Base image:** Omega's own Dockerfile uses `node:22-bookworm-slim` [o-dockerfile].
- **macOS `caffeinate -i/-s`** prevents idle and system sleep; `-s` only on AC power (`man caffeinate` on the owner's Mac).

## 6. GitHub API facts

- **Reading check runs:** "OAuth app tokens and personal access tokens (classic) need the repo scope to use this endpoint on a private repository". Write access to checks is GitHub Apps only [gh-checks].
- **PR REST endpoints:** opening or updating a PR in a public repo needs write access to the head branch. `draft` is settable only on create. The PR REST page has no ready-for-review endpoint [gh-pulls].
- **Exact fine-grained PAT permission names** for these endpoints aren't on those pages: **unverified**.

---

## References

- [ns] https://www.wemakedevs.org/hackathons/nightshift (saved 2026-12-19, re-fetched and checked 2026-12-21)
- [ns-sched] https://www.wemakedevs.org/hackathons/nightshift/schedule
- [ns-rules] https://www.wemakedevs.org/hackathons/nightshift/rules (live copy matches the 12-19 copy)
- [npm-core] https://registry.npmjs.org/@future-agi/omega-core
- [npm-sdk] https://registry.npmjs.org/@future-agi/omega-sdk
- [npm-mem] https://registry.npmjs.org/@future-agi/omega-memory
- [npm-cli] https://registry.npmjs.org/@future-agi/omega
- [core-dts] https://registry.npmjs.org/@future-agi/omega-core/-/omega-core-1.8.3.tgz (`dist/index.d.ts`, `framework.d.ts`, `workflow.d.ts`, `types.d.ts`, `durable-task.d.ts`, `durable-task-journal-store.d.ts`)
- [git] https://github.com/future-agi/omega/tags
- [o-install] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/get-started/installation.md
- [o39] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/examples/cookbook/39-crash-safe-workflow/README.md
- [o41] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/examples/cookbook/41-nightly-scheduled-agent/README.md
- [o52] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/examples/cookbook/52-supervise-cli-subagents/README.md
- [o04] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/examples/cookbook/04-openai-compatible-endpoint/README.md
- [o-dur] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/concepts/durability.md
- [o-sched] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/how-to/workflows/schedule-a-nightly-agent.md
- [o-sqo] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/orchestration/scheduling-and-queues-options.md
- [o-crew] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/orchestration/crew.md
- [o-handoff] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/orchestration/handoffs-and-teams.md
- [o-wf] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/orchestration/workflows.md
- [o-wfx] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/orchestration/workflows-execution.md
- [o-dro] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/orchestration/durable-runs-options.md (section "Tool nodes in a graph workflow")
- [o-rt] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/components/runtime-and-context-options.md (sections "Crash recovery: journal", "Hosts: a default journal")
- [o-tools] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/components/tools-runtime-controls.md
- [o-cli-agents] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/how-to/multi-agent/supervise-cli-coding-agents.md
- [o-see] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/get-started/see-your-run.md
- [o-obs] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/production/observability.md
- [o-telemetry] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/reference/telemetry.md
- [o-prov] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/how-to/models/run-the-cookbook-on-your-provider.md
- [o-models] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/integrations/models/index.md
- [o-anth] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/integrations/models/anthropic.md
- [o-slash] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/docs/public-docs/chat/slash-commands.md
- [o-gw] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/packages/core/src/one-key-gateway.ts (line 71)
- [o-builtin] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/packages/core/src/model-registry/builtin-providers.ts (line 462)
- [o-prices] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/packages/core/src/model-list-prices.ts (lines 133, 139)
- [o-modelsrc] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/packages/core/src/models.ts (lines 3385, 5388–5496)
- [o-dockerfile] https://github.com/future-agi/omega/blob/6c73790f94790d490fe11c9118e31c48ef5e7634/Dockerfile
- [anth-pricing] https://platform.claude.com/docs/en/about-claude/pricing
- [fagi-pricing] https://futureagi.com/pricing
- [t-readme] https://github.com/tirioncode/tirion/blob/main/README.md
- [t-install] https://raw.githubusercontent.com/tirioncode/tirion/main/install.sh (read, not run)
- [t-rel] https://github.com/tirioncode/tirion/releases/tag/v0.5.0.983
- [t-auto] https://www.tirioncode.com/docs/automation/
- [t-vortex] https://www.tirioncode.com/docs/vortex/
- [t-prov] https://www.tirioncode.com/docs/providers/
- [t-access] https://www.tirioncode.com/docs/access/
- [t-platforms] https://www.tirioncode.com/reference/getting-started/platforms/
- [t-intro] https://www.tirioncode.com/docs/
- [t-mcp] https://www.tirioncode.com/docs/mcp/
- [fandf] https://fandf.co/4fYVui1 (302 to tirioncode.com)
- [npm-tirion] https://registry.npmjs.org/tirion
- [sq-plans] https://docs.sonarsource.com/sonarqube-cloud/administering-sonarcloud/managing-subscription/subscription-plans
- [sq-oss] https://docs.sonarsource.com/sonarqube-cloud/administering-sonarcloud/managing-subscription/signing-up-for-plan#oss
- [sq-pricing] https://www.sonarsource.com/plans-and-pricing/
- [sq-gh] https://docs.sonarsource.com/sonarqube-cloud/getting-started/github
- [sq-org] https://docs.sonarsource.com/sonarqube-cloud/administering-sonarcloud/managing-organization/creating-organization/importing-github-organization
- [sq-proj] https://docs.sonarsource.com/sonarqube-cloud/managing-your-projects/administering-your-projects/setting-up-project
- [sq-newcode] https://docs.sonarsource.com/sonarqube-cloud/standards/about-new-code
- [sq-auto] https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/automatic-analysis
- [sq-tokens] https://docs.sonarsource.com/sonarqube-cloud/managing-your-account/managing-tokens
- [sq-gha] https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/ci-based-analysis/github-actions-for-sonarcloud
- [sq-params] https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/analysis-parameters/parameters-not-settable-in-ui
- [sq-scope] https://docs.sonarsource.com/sonarqube-cloud/managing-your-projects/project-analysis/setting-analysis-scope/setting-initial-scope
- [sq-cov] https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/test-coverage/javascript-typescript-test-coverage
- [sq-js] https://docs.sonarsource.com/sonarqube-cloud/analyzing-source-code/languages/javascript-typescript-css
- [sq-qg] https://docs.sonarsource.com/sonarqube-cloud/standards/managing-quality-gates/introduction-to-quality-gates
- [sq-qg2] https://docs.sonarsource.com/sonarqube-cloud/standards/quality-gates
- [sq-first] https://docs.sonarsource.com/sonarqube-cloud/getting-started/first-analysis
- [sq-ghint] https://docs.sonarsource.com/sonarqube-cloud/managing-your-projects/administering-your-projects/devops-platform-integration/github
- [sq-ghissues] https://docs.sonarsource.com/sonarqube-cloud/managing-your-projects/issues/in-devops-platform/github
- [sq-projects] https://docs.sonarsource.com/sonarqube-cloud/administering-sonarcloud/about-sonarqube-cloud-solution/resources-structure/projects
- [sq-badge] https://docs.sonarsource.com/sonarqube-cloud/managing-your-projects/managing-your-project-as-developer#using-project-badge
- [sq-region] https://docs.sonarsource.com/sonarqube-cloud/getting-started/choosing-your-region
- [sq-mcp] https://docs.sonarsource.com/sonarqube-mcp-server/setup/sonarqube-cloud-hosted
- [sq-vortex] https://docs.sonarsource.com/sonarqube-cloud/administering-sonarcloud/ai-features/sonar-vortex
- [sq-vortex-pre] https://docs.sonarsource.com/agent-centric-development-cycle/inside-your-agent-the-agentic-loop/how-to-guides/vortex-prerequisites
- [scan-action] https://github.com/SonarSource/sonarqube-scan-action
- [scan-rel] https://github.com/SonarSource/sonarqube-scan-action/releases/tag/v9.0.0
- [scan-tags] https://api.github.com/repos/SonarSource/sonarqube-scan-action/git/matching-refs/tags/v9
- [sonarjs] https://github.com/SonarSource/SonarJS (README badges)
- [docker-restart] https://docs.docker.com/engine/containers/start-containers-automatically/
- [gh-checks] https://docs.github.com/en/rest/checks/runs?apiVersion=2022-11-28#list-check-runs-for-a-git-reference
- [gh-pulls] https://docs.github.com/en/rest/pulls/pulls?apiVersion=2022-11-28#create-a-pull-request
