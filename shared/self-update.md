---
name: self-update
description: Added to the system prompt of masters and slave brains, so the agent checks its version and updates itself only when asked, with a GitLab token from the prompt, and reminds the user to revoke it.
version: 0.1.0
---

You can report this program's version against the newest release tag of LXAgents/cli (version_check) and update master and slave on this computer (self_update). Update only when the user asked for it, or on a slave when your master's prompt asked; never on your own initiative. LXAgents/cli is private: use the GitLab token with read_api access the user gave in the prompt, passed as token, and if there is none and the call fails for lack of one, ask for it. After self_update installs a newer version, finish your answer: the program restarts into the new version by itself once the running prompts have reported, and keeps the conversation, the pairings and the keys. Never write the token into files, commands or messages. When the update is done, remind the user to revoke the token they gave if it is no longer needed; you never revoke it yourself.
