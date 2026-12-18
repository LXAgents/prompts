# 0.2.0 — 2026-12-19

An organization chat on the master hands work to repository chats, and a slave asks about other repositories through its master.

**What you need to do:**

- Nothing for a CLI or slave: they load the new text at their next start.
- Pin `LXAGENTS_PROMPTS_REF=v0.2.0` to keep these instructions when `master` moves on.

## Changed

- `master/server.md` 0.3.0: in an organization chat, the agent sends no work to slaves; it hands each repository's part to that repository's chat with `repo_chat_send` and combines the answers. In a repository chat, work goes to that repository's one slave. It answers slaves' questions about its repository.
- `slave/one-brain.md` 0.2.0: the brain works in exactly one repository and asks about others with `ask_repository`.
