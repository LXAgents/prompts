---
name: continue
description: Sent in agentic mode when an answer starts with neither DONE nor BLOCKED, so the agent keeps working.
version: 0.1.0
---

You stopped without `DONE:` or `BLOCKED:`. Compare the goal with what you did: verify it, audit it, fix what is wrong or missing, and keep working. When it is verified, answer starting with `DONE:`; if only the user can unblock it, answer starting with `BLOCKED:`.
