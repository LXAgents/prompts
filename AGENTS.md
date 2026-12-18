# Agent Entry File

`LXAgents/prompts`: the agent instructions (system prompts) the LXAgents CLI downloads at start. Written for AI agents; human docs are `README.md`.

## Workspace (strict)

This repository works only together with the five other LXAgents repositories. Before any task, all six must be cloned as sibling folders of this one:

| Folder | Repository |
|---|---|
| `libs` | https://gitlab.com/LXAgents/libs (private) |
| `cli` | https://gitlab.com/LXAgents/cli (private) |
| `prompts` | https://github.com/LXAgents/prompts (public) |
| `master` | https://gitlab.com/LXAgents/master (private) |
| `slave` | https://gitlab.com/LXAgents/slave (private) |
| `skills` | https://github.com/LXAgents/skills (public) |

1. From this repository's root, list what is missing: `for r in libs cli prompts master slave skills; do test -d ../$r/.git || echo "$r"; done`
2. Clone each missing one next to this repository: `git clone {Repository URL}.git ../{Folder}`. The private repositories need git credentials for gitlab.com, such as a credential helper that reads `GITLAB_API_KEY`. Never put a token in the URL or on a command line.
3. If any clone fails, stop: do no work in this repository, and tell the owner which repositories could not be cloned and the error git gave.

This rule comes from the owner and has no exceptions.

## Repository Map

- `{folder}/{file-name}.md` — one instruction per file: frontmatter (`name`, `description`, `version`), then the text the CLI sends to the model as written. Folders: `shared/` (master and slave), `master/`, `slave/`, `sub-agent/`.
- `wiki/logs/{major}/{minor}/{patch}/CHANGELOG.md` — release notes; tags `v{version}`.
- `README.md` — layout, how the CLI loads the files, variables, security.
- `.agents/skills/` — this repository's procedures.
- `.agents/history/` — task records; index: [history-index](.agents/history/history-index.md).

## Skills

- [Add an Agent Instruction](.agents/skills/add-agent-instruction/SKILL.md) — before adding, changing, moving or removing a prompt file (`shared/`, `master/`, `slave/`, `sub-agent/`).

## Rules

- The repository is public and every agent obeys it: no secrets, tokens or personal details, and no change merged without review.
- Renaming or removing a prompt file (`shared/`, `master/`, `slave/`, `sub-agent/`) breaks every CLI release that loads it; the CLI then falls back to its built-in text.
- Never commit `.env` or `.agents/plans/`.
