---
name: Working Tasks
description: Task record for prompts 0.3.0 - agents send independent tool calls together, also several calls of one tool.
tags: [agents/history]
date: 2026-12-19
updated: 2026-12-19
---

# Working Tasks

Goal: an agent uses several tools, and the same tool several times, in one reply, so the work takes fewer model requests and tokens. Asked for by the owner.

Order across repositories: this repository first, then `LXAgents/libs` 0.6.0 (built-in copies, the loop), `LXAgents/slave` 0.7.0, `LXAgents/master` 0.8.0.

| # | Task | Branch | PR |
|---|---|---|---|
| 1 | The record | `plan/working-tasks` | #18 |
| 2 | Independent tool calls go together | `feat/tool-batches` | #19 |
| 3 | Release 0.3.0 | `release/0.3.0` | #20 |

## Tasks

### Task 1 — plan/working-tasks

- This record and its line in the history index.

### Task 2 — feat/tool-batches

- `shared/system.md` 0.3.0: independent tool calls go together in one reply, also several of the same tool.
- `master/server.md` 0.4.0: an organization chat sends independent parts for several repositories in one reply; `LXAgents/master` 0.8.0 runs them at the same time.

### Task 3 — release/0.3.0

- Changelog `wiki/logs/0/3/0/CHANGELOG.md`. The tag `v0.3.0` is made on the merged default branch.
