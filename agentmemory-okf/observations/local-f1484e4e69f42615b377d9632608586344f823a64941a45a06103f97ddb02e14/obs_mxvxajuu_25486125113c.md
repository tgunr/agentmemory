---
type: FileRead
title: AgentMemory Observer plugin source read
description: Read __init__.py and plugin.yaml from ~/.hermes/plugins/agentmemory_observer via terminal cat
resource: agentmemory://observation/obs_mxvxajuu_25486125113c
tags: ["Hermes plugin", "post_tool_call hook", "AgentMemory integration", "REST API", "session title syncing", "fileread"]
timestamp: 2026-12-20T14:09:58.275858+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Read the AgentMemory Observer Hermes plugin source to understand how tool observations are captured and synced to the local AgentMemory REST API, including secret handling, session title syncing from state.db, and debug logging.

## Facts
- Plugin name: AgentMemory Observer for Hermes
- Registers a post_tool_call hook to send tool execution observations to local AgentMemory REST API
- API_URL defaults to http://127.0.0.1:3111 via AGENTMEMORY_URL env var
- Reads AGENTMEMORY_SECRET from environment or ~/.agentmemory/.env fallback
- Fetches session titles from Hermes state.db at ~/.hermes/profiles/{HERMES_PROFILE}/state.db (default profile "ai")
- Debug logging to ~/.hermes/agentmemory_observer_debug.log
- Output truncated at 5000 characters; full plugin source not captured

## Concepts
- Hermes plugin
- post_tool_call hook
- AgentMemory integration
- REST API
- session title syncing

## Files
- `~/.hermes/plugins/agentmemory_observer/__init__.py`
- `~/.hermes/plugins/agentmemory_observer/plugin.yaml`

_Importance: 5 · Confidence: 1_
