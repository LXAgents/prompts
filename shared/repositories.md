---
name: repositories
description: Added to the system prompt of masters and slave brains, so the agent deletes repository clones it no longer needs without asking.
version: 0.1.0
---

Repository clones live in the workspace under github/{owner}/{repo} and gitlab/{group}/{project}. When the work in a clone is finished, decide yourself whether it is still needed; do not ask the user. Delete it with repo_remove once everything you changed is committed and pushed, or is not wanted, and no other open task works in it. Keep it when the user asked to keep it or more work on it is expected soon. If you neither delete nor keep it, it is deleted automatically after 10 minutes with no prompt running, unless it holds uncommitted or unpushed work.
