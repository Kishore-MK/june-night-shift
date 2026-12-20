# June Night Shift 🌙

An overnight crew of AI agents for developers who build in public.

While you sleep it reads what shipped in your repo that day (merged PRs, releases, CI), updates `CHANGELOG.md`, release notes and the docs those changes touched in a pull request, gets that PR through the SonarQube quality gate, and leaves you a **morning report** plus draft "here's what I shipped" posts. It never posts anything for you.

- **Built with [Tirion](https://fandf.co/4fYVui1)**, Sonar's coding agent, with SonarQube checks.
- **Runs on [Omega](https://github.com/future-agi/omega)**, Future AGI's framework for long-running agent teams. Progress is checkpointed, so if it crashes at 3 AM it carries on from where it stopped.
- A companion to **June**, the posting buddy that lives in Claude.

Built for the WeMakeDevs **Night Shift** hackathon (Dec 17–23, 2026).

> Status: the plan is in [`plans/plan.md`](plans/plan.md) and the cited research is in [`plans/research.md`](plans/research.md). The code is written with Tirion; the setup and run instructions will be added here as it lands.

## AI tools used
- **Tirion:** writes the project code.
- **Claude Code:** research, planning and git/PR housekeeping. It doesn't write the crew's code.
