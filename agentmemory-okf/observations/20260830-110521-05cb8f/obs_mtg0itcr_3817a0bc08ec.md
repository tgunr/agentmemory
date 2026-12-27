---
type: FileRead
title: Read ~/.hermes/scripts/am.py CLI front-end
description: AgentMemory command-line client exposing /am slash commands
resource: agentmemory://observation/obs_mtg0itcr_3817a0bc08ec
tags: ["AgentMemory client", "CLI front-end", "Bearer auth", "fileread"]
timestamp: 2026-08-30T16:17:14.519706+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 3
confidence: 1
---
# Summary

Displayed the first 80 lines of am.py, revealing a small stdlib-only CLI client that wraps the local AgentMemory HTTP API. It exposes search/status/remember/recall/grep subcommands and authenticates using the last AGENTMEMORY_SECRET value from ~/.agentmemory/.env.

## Facts
- File located at ~/.hermes/scripts/am.py, Python 3 stdlib only
- Targets AgentMemory service at http://localhost:3111 (com.github.agentmemory launchd)
- Subcommands: search, status, remember, recall, grep
- Secret read from last AGENTMEMORY_SECRET= line in ~/.agentmemory/.env (placeholder line may precede real one)
- Uses urllib with Bearer token auth via _post/_get helpers
- _as_text normalizes facts returned as string or list of lines
- _snippet truncates text to 240 chars with ellipsis

## Concepts
- AgentMemory client
- CLI front-end
- Bearer auth

## Files
- `~/.hermes/scripts/am.py`
- `~/.agentmemory/.env`

_Importance: 3 · Confidence: 1_
