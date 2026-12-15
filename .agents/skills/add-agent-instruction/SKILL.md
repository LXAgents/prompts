---
name: add-agent-instruction
description: Add, change, move or remove an agent instruction file in this repository, which the LXAgents CLI downloads at start. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/prompts
  updated: "2026-12-16"
---

# Add an Agent Instruction

Change the prompts the LXAgents CLI loads without breaking a released CLI.

## When to Use

- Before you add, edit, move or remove any prompt file (`shared/`, `master/`, `slave/`, `sub-agent/`).

## Prerequisites

- Know which CLI part uses the instruction: both programs (`shared/`), `master/`, `slave/`, or `sub-agent/`.

## Steps

1. Pick the path `{folder}/{file-name}.md`: the folder is the CLI part from the prerequisite, the file name is lowercase kebab-case.
2. Start the file with frontmatter, then a blank line, then the instruction:
   ```markdown
   ---
   name: {file-name}
   description: {one line saying where the CLI uses it}
   version: 0.1.0
   ---
   ```
   Never put a colon followed by a space in a value: unquoted YAML rejects it. A new file starts at `0.1.0`. On every change, raise `version`: patch for wording, minor for new or changed rules, major when the meaning changes. Everything after the frontmatter is sent to the model as written: no HTML comments, no notes to maintainers.
3. Use tool names exactly as the CLI defines them (`create_sub_agent`, `send_msg_to_master`, `task_close`). A misspelt tool name is an instruction the model cannot follow.
4. Write no secret, token, personal detail or join token: the repository is public.
5. An edit to an existing file needs nothing else: the CLI loads it at its next start.
6. A new file is loaded only after the CLI loads it by name: add it to the CLI's prompt list (`src/agent/prompts.rs` in `LXAgents/cli`) with a built-in copy, in a CLI merge request.
7. Never rename or remove a file a released CLI loads. Add the new file, release the CLI that uses it, then remove the old file once no supported release loads it.
8. Add or update the file's row in the `README.md` layout table.

## Verification

- `git ls-files {folder}` lists the file at the path from step 1.
- `head -n 5 {folder}/{file-name}.md` shows `---`, `name: {file-name}`, `description:`, `version:` and `---`.
- No frontmatter value contains `: `: `sed -n '2,4p' {folder}/{file-name}.md | cut -d' ' -f2- | grep -c ': '` prints `0`.
- The file is UTF-8 and under 64 KB, the CLI's size limit: `wc -c {folder}/{file-name}.md`.
- After the merge, `curl -fsS https://raw.githubusercontent.com/LXAgents/prompts/master/{folder}/{file-name}.md` prints the new text (allow about 5 minutes for the cache).
