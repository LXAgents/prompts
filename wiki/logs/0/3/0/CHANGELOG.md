# 0.3.0 — 2026-12-19

Agents send tool calls that do not need each other together, in one reply, so the work takes fewer model requests and tokens.

**What you need to do:**

- Nothing for a CLI, slave or master: they load the new text at their next start.
- Pin `LXAGENTS_PROMPTS_REF=v0.3.0` to keep these instructions when `master` moves on.

## Changed

- `shared/system.md` 0.3.0: independent tool calls go together in one reply, also several calls of the same tool.
- `master/server.md` 0.4.0: an organization chat sends independent parts for several repositories in one reply.
