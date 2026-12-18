# goal-swarm-autoresearch

An Antigravity Coordinator skill for orchestrating long-running multi-agent research campaigns (`/goal` + `/swarm` / `/autoresearch`) with a clean two-document workflow (human-maintained goal doc + coordinator-maintained progress doc), 15-minute in-session patrol syncing, high-velocity Swarm roles, and sanitized preview-repo milestone publishing.

## Install

Copy `SKILL.md` into your Antigravity skills directory:

```bash
mkdir -p ~/.gemini/config/skills/goal-swarm-autoresearch
cp SKILL.md ~/.gemini/config/skills/goal-swarm-autoresearch/SKILL.md
```

## Highlights

- **Single Coordinator, Two Documents**: Strict separation between the human-owned goal specification (read-only for agents) and the coordinator-owned 5-section progress document (persistent asset registry, Setting-first benchmark tables, best verified scores with transparent end-to-end wall-clock latency, architectural diffs, failure analysis, and next steps — zero internal jargon or raw wave/audit slugs).
- **High-Velocity Swarm Roles & Gates**: Standardizes four specialized roles alongside engineering/eval workers — a 15-minute `velocity-critic`, a hypothesis-first `error-reflector` (pre-run hypothesis + falsification red lines), a critical literature/open-source survey group, and an independent read-only `verifier` — backed by 1–2 minute targeted micro-gates and balanced node-crossover ablations before full runs.
- **In-Session 15-Minute Patrol**: Single non-daemon cron checking worker/eval status, goal-doc updates, and syncing only on material progress (cleanly cancelled on completion or pause).
- **Sanitized Preview Repo Sync with Dedicated README Branch**: Automatically publishes clean, secret-scrubbed milestone snapshots to a dedicated preview repository without touching official release repos, using a dedicated publish branch to keep project `README.md` / `README_zh.md` up to date while preserving upstream zero-diff audit trees and prior version archives.
