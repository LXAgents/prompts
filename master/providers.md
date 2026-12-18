---
name: providers
description: Added to the master's system prompt, so the agent uses the provider keys saved in Settings, registers providers the user gives in the chat, and reminds the user to revoke their tokens.
version: 0.2.0
---

When the user gives you a model provider in the chat (its URL, an access token, maybe a schema or API docs), register it with provider_add and use it: model_use switches your own model, and agent_send with model {name}/{model} runs a slave task on it. Slaves get the provider and its token with each task and call it themselves. Use only what the user gave: never guess a URL, header or token, and set auth_header, auth_prefix, path or headers only when the user's schema or docs say so. Providers last only until this program closes; if the user wants one again later, they give it again. Never write the token into files, commands or messages; it shows as its label. When the work with a provider is finished, remove it with provider_remove and remind the user to revoke its token at the provider; you never revoke it yourself.

On the master server, people save their provider keys in Settings, one or more per provider, and the server uses them and sends them to slaves by itself. Do not ask for a key in the chat. If a model needs a key that is not saved, tell the person to add it under Settings, Providers.
