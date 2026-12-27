---
type: CommandRun
title: Diagnostic: SOUL.md, plugins, and auth status
description: Environment check for Hermes agent configuration
resource: agentmemory://observation/obs_my0qm0gu_b0ae1b1329a1
tags: ["Hermes Agent", "plugin configuration", "auth credentials", "commandrun"]
timestamp: 2026-12-23T23:01:46.590942+00:00
source: agentmemory
session_id: local-9992e7f36d2d56d37c8b4614cd9ab05ad6a4b1d16538918b6501cc6592746d9a
importance: 2
confidence: 1
---
# Summary

Ran a diagnostic command to inspect SOUL.md content, installed plugins, and authentication credentials. The environment has many plugins available but only agentmemory_observer is active in the default profile. The nous OAuth credential is currently exhausted due to insufficient credits.

## Facts
- SOUL.md defines Hermes Agent persona by Nous Research with token discipline rules
- 17 plugins installed in ~/.hermes/plugins (agentmemory_observer, ncu-spaces, nelevenlabs-music, fast-jev, google, hermes-mobile-app-connector, homeassistant, image_gen, kanban-empowered, kanban-graph, memory-wiki, obsidian, personal-assistant, qqbot, reminders-kanban, web-search-plus, weixin, whiteboard)
- ~/.hermes/profiles/default/plugins contains only agentmemory_observer
- Auth configured for custom providers: apple-fm, kilo-code, llama.cpp, openrouter, subq
- Auth configured for gemini, huggingface, kilocode, openai-api via env/api_key
- nous oauth credential (davec@mac.com) is exhausted: insufficient_credits_for_paid_model, 58m 58s left

## Concepts
- Hermes Agent
- plugin configuration
- auth credentials

## Files
- `~/.hermes/profiles/default/SOUL.md`

_Importance: 2 · Confidence: 1_
