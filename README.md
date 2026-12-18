# prompts

The agent instructions (system prompts) of the [LXAgents CLI](https://gitlab.com/LXAgents/cli).
The CLI's `master` and `slave` programs download these files when they start, so an
instruction can change without a new CLI release.

## Layout

Every instruction is one Markdown file at `{folder}/{file-name}.md`. The folder says
which part of the CLI uses it.

| File | Used by | Purpose |
|---|---|---|
| `shared/system.md` | `master` and `slave` | The base rules every conversation starts with |
| `shared/compact.md` | `master` and `slave` | Asks the model to summarize a long conversation so it can continue |
| `shared/agentic.md` | `master` and `slave` | Added to each request in agentic mode (always on slaves): work alone, verify, audit and fix until done; answer with `DONE:` or `BLOCKED:` |
| `shared/repositories.md` | `master` and `slave` | Added to the system prompt (not sub-agents): decide without asking when to delete a repository clone with `repo_remove`; unused clones go after 10 minutes; on a delete request, ask whether the clone or the remote repository is meant; in agentic work rename a remote repository instead of deleting it |
| `shared/self-update.md` | `master` and `slave` | Added to the system prompt (not sub-agents): report the version with `version_check` and update with `self_update` only when asked, using the GitLab token from the prompt; the program restarts by itself keeping its work; remind the user to revoke the token |
| `shared/continue.md` | `master` and `slave` | Sent in agentic mode when an answer is neither `DONE:` nor `BLOCKED:` |
| `master/providers.md` | `master` | Added to the system prompt: register model providers the user gives in the chat with `provider_add`, use them with `model_use` or for slave tasks, remove them and remind the user to revoke the token; on the server, keys saved in Settings are used without asking |
| `master/decide.md` | `master` | Sent when the user leaves a question unanswered past the answer time limit (`LXAGENTS_ANSWER_SECONDS`, 10 minutes by default) |
| `master/server.md` | `master` server | Added to the system prompt: no local work, act as the signed-in person, code work reaches each repository's one slave through that repository's chat (organization chats use `repo_chat_send`), answer slaves' questions about this repository, stay in the chat's place and role, title a new chat on its first prompt with `chat_title_set` and later only when asked |
| `slave/one-brain.md` | `slave` (libs 0.3.0 and later) | Added for the one brain of a slave, which gets every prompt and remembers the earlier ones; it works in one repository and asks about others with `ask_repository` |
| `slave/brain.md` | `slave` (before libs 0.3.0, CLI up to 0.9.0) | Added for a slave brain: one task from one master |
| `sub-agent/sub-agent.md` | `slave` | Added for a sub-agent of a slave brain |
| `sub-agent/no-forge.md` | `slave` | Appended to a sub-agent's task: it has no GitHub or GitLab keys |

Each file starts with YAML frontmatter, then the instruction:

```markdown
---
name: system
description: Base rules every LXAgents CLI conversation starts with, in master and slave.
version: 0.1.0
---

You are LXAgents, ...
```

- `name`: the file name without `.md`.
- `description`: one line saying where the CLI uses the instruction.
- `version`: the instruction's own version, `Major.Minor.Patch`, starting at `0.1.0`. Raise the
  patch for wording, the minor for new or changed rules, the major when the meaning changes.

The CLI removes the frontmatter and sends everything after it to the model as written.

## How the CLI loads them

At start, the CLI fetches each file it needs from

```
https://raw.githubusercontent.com/LXAgents/prompts/{ref}/{folder}/{file-name}.md
```

and saves a copy in its data folder. If a fetch fails, it uses the saved copy; with no saved
copy, it uses the text built into the program. A failed fetch never stops the CLI.

| Variable | Default | Meaning |
|---|---|---|
| `LXAGENTS_PROMPTS_REF` | `master` | Branch, tag or commit to load from |
| `LXAGENTS_PROMPTS_URL` | `https://raw.githubusercontent.com/LXAgents/prompts` | Base URL, for a fork or a mirror |
| `LXAGENTS_PROMPTS` | (unset) | `builtin` uses only the text built into the program |

Raw GitHub content is cached for about 5 minutes, so a change reaches running agents within
that time, at their next start.

## Changing an instruction

- Editing an existing file takes effect at the CLI's next start, with no release.
- A new file is used only after the CLI is changed to load it.
- Keep tool names exactly as the CLI defines them, for example `create_sub_agent`.

## Security

Whoever can push to this repository decides what every LXAgents agent is told to do.
Protect `master` with required reviews and no force pushes, and pin
`LXAGENTS_PROMPTS_REF` to a tag or commit on machines that must not follow `master`.
Never put a secret, a token or a personal detail in a prompt: this repository is public.

## License

MIT, see [LICENSE](LICENSE).
