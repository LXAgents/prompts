# 0.1.0 — 2026-12-18

The first tagged release. The master server's instructions know about several chats per place, provider keys saved in Settings and one slave per repository, and every agent asks before it deletes a repository on request.

**What you need to do:**

- Nothing for a CLI or slave: they load the new text at their next start.
- Pin `LXAGENTS_PROMPTS_REF=v0.1.0` to keep these instructions when `master` moves on.

## Added

- `master/server.md`: title a chat with `chat_title_set` on its first prompt when it has no title; later only when the person asks.
- `master/server.md`: a slave works in one repository, which it clones by itself; work across repositories belongs in an organization chat.

## Changed

- `shared/repositories.md` 0.2.0: on a delete request, ask whether the workspace clone or the repository on GitHub or GitLab is meant. In agentic work, never delete a remote repository; rename it and wait.
- `master/providers.md` 0.2.0: on the server, provider keys come from Settings; the agent never asks for one in the chat.
