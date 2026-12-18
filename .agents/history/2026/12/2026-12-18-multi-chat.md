---
name: Multiple Chats
description: Task record for prompts 0.1.0 - instructions for chat titles, settings-held provider keys, one slave per repository, and asking before deleting a repository.
tags: [agents/history]
date: 2026-12-18
updated: 2026-12-18
---

# Multiple Chats

Goal: the master server gets several chats per place, saved provider keys and one slave per repository. The instructions here tell the agent how to behave with them. Asked for by the owner.

Order across repositories: prompts, then `LXAgents/libs` (built-in copies), `LXAgents/slave`, `LXAgents/master`, `LXAgents/skills`.

| # | Task | Branch | PR |
|---|---|---|---|
| 1 | The record | `plan/multi-chat` | |
| 2 | Ask before deleting a repository; in agentic work rename, never delete | `feat/repo-delete` | |
| 3 | Chat titles, provider keys from settings, one slave per repository | `feat/chat-title` | |
| 4 | Release 0.1.0 | `release/0.1.0` | |

## Tasks

### Task 1 — plan/multi-chat

- This record and its line in the history index.

### Task 2 — feat/repo-delete

- `shared/repositories.md` 0.2.0: on a delete request the agent asks whether the workspace clone or the remote repository is meant. In agentic work it never deletes a remote repository; when it needs the name it renames the original and waits.
