# Agent Entry File

`LXAgents/prompts`: the agent instructions (system prompts) the LXAgents CLI downloads at start. Written for AI agents; human docs are `README.md`.

## Repository Map

- `{folder}/{file-name}.md` — one instruction per file: frontmatter (`name`, `description`, `version`), then the text the CLI sends to the model as written. Folders: `shared/` (master and slave), `master/`, `slave/`, `sub-agent/`.
- `README.md` — layout, how the CLI loads the files, variables, security.
- `.agents/skills/` — this repository's procedures.

## Skills

- [Add an Agent Instruction](.agents/skills/add-agent-instruction/SKILL.md) — before adding, changing, moving or removing a prompt file (`shared/`, `master/`, `slave/`, `sub-agent/`).

## Rules

- The repository is public and every agent obeys it: no secrets, tokens or personal details, and no change merged without review.
- Renaming or removing a prompt file (`shared/`, `master/`, `slave/`, `sub-agent/`) breaks every CLI release that loads it; the CLI then falls back to its built-in text.
- Never commit `.env` or `.agents/plans/`.
