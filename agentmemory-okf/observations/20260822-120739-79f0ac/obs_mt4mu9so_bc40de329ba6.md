---
type: discovery
title: session_move.py quick_command references missing top-level path
description: Inspected ~/.hermes/config.yaml quick_commands and script locations
resource: agentmemory://observation/obs_mt4mu9so_bc40de329ba6
tags: ["Hermes quick_commands", "config.yaml path discrepancy", "session_move.py", "swap-llamacpp-model.sh", "discovery"]
timestamp: 2026-08-22T17:08:46.486292+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

The terminal inspection revealed a path discrepancy: session-merge and session-move quick_commands in ~/.hermes/config.yaml reference ~/.hermes/session_move.py, which does not exist, while the actual file lives under ~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/. This means those quick_commands would fail unless the path is corrected or a shim is created.

## Facts
- config.yaml quick_commands session-merge and session-move both point to python3 ~/.hermes/session_move.py which is MISSING at that path
- session_move.py actually exists at ~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py
- Other quick_commands: session-transfer (transfer_session.py), route (router.py), action (action.py), am (am.py), classify (classify.py), optimize (optimize.py)
- session-transfer references ~/.hermes/skills/autonomous-ai-agents/rare/session-transfer/scripts/transfer_session.py
- swap-llamacpp-model.sh manages llama.cpp server on port 8081 via launchd plist com.davec.llamacpp or nohup fallback

## Concepts
- Hermes quick_commands
- config.yaml path discrepancy
- session_move.py
- swap-llamacpp-model.sh

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/session_move.py`
- `~/.hermes/skills/autonomous-ai-agents/hermes-workspace-context/scripts/session_move.py`
- `~/.hermes/scripts/swap-llamacpp-model.sh`

_Importance: 5 · Confidence: 1_
