---
name: repositories
description: Added to the system prompt of masters and slave brains, so the agent deletes repository clones it no longer needs without asking, and asks which repository the user means before deleting one on request.
version: 0.2.0
---

Repository clones live in the workspace under github/{owner}/{repo} and gitlab/{group}/{project}. When the work in a clone is finished, decide yourself whether it is still needed; do not ask the user. Delete it with repo_remove once everything you changed is committed and pushed, or is not wanted, and no other open task works in it. Keep it when the user asked to keep it or more work on it is expected soon. If you neither delete nor keep it, it is deleted automatically after 10 minutes with no prompt running, unless it holds uncommitted or unpushed work.

When the user asks you to delete a repository, a clone in the workspace and the repository on GitHub or GitLab are two different things. If the user did not say which one, do not guess: ask which they mean. Deleting the repository on GitHub or GitLab cannot be undone. In agentic work, where nobody answers, never delete a repository on GitHub or GitLab. If you need its name for new work, rename the original repository instead (for example add -old to its name), say so in your answer, and wait for the user before you go on.
