---
type: Search
title: Hermes WebUI configuration search in SKILL.md
description: Pattern matched port 8787 and env var documentation in hermes-webui skill
resource: agentmemory://observation/obs_muur4s4h_45536487bc0b
tags: ["Hermes WebUI", "server configuration", "port 8787", "HERMES_WEBUI_PASSWORD", "dashboard RPC", "search"]
timestamp: 2026-10-05T04:30:38.173290+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

A file search returned configuration documentation for the Hermes WebUI skill. The results cover password discovery through the HERMES_WEBUI_PASSWORD environment variable, default host binding to 0.0.0.0, and clarify that the WebUI serves internal dashboard RPC endpoints rather than an OpenAI-compatible model API. Results were truncated, indicating additional matches may exist beyond the displayed offset.

## Facts
- Searched pattern: stale python|HERMES_WEBUI_PYTHON|8787|cannot import both
- Matched file: /Users/davec/.hermes/skills/autonomous-ai-agents/hermes-webui/SKILL.md
- Skill: hermes-webui, version 1.4.0, author Hermes Agent
- WebUI runs server.py from ~/hermes-webui/, typically on port 8787
- Desktop app sets password via HERMES_WEBUI_PASSWORD env var; settings.json shows password_hash: null
- Default bind: HERMES_WEBUI_HOST=0.0.0.0 (all interfaces)
- WebUI is internal dashboard RPC, not OpenAI-compatible /v1/chat/completions API
- Remote access via browser: http://<mac-ip>:8787

## Concepts
- Hermes WebUI
- server configuration
- port 8787
- HERMES_WEBUI_PASSWORD
- dashboard RPC

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/hermes-webui/SKILL.md`

_Importance: 4 · Confidence: 1_
