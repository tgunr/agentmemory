---
type: Search
title: Located USAGE_HINT and bang_shell imports in run_inbound.py
description: Grep of gateway/run_inbound.py for usage hint and bang shell integration points
resource: agentmemory://observation/obs_mufdpv75_2ca711c93b6a
tags: ["gateway inbound handler", "bang_shell command approval", "USAGE_HINT", "search"]
timestamp: 2026-09-24T10:18:34.667961+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 2
confidence: 1
---
# Summary

A terminal grep searched the inbound gateway handler for usage-hint logic and bang shell imports. The results show the handler sets event.text from USAGE_HINT and imports command approval/execution helpers from gateway.bang_shell, indicating bang commands are processed within the inbound event flow.

## Facts
- In ~/.hermes/hermes-agent/gateway/run_inbound.py line 1251, event.text is assigned USAGE_HINT.
- In the same file line 1255, `from gateway.bang_shell import check_bang_approval, is_bang_command, run_bang_command` is used.
- Grep exited with code 0, confirming both matches exist.

## Concepts
- gateway inbound handler
- bang_shell command approval
- USAGE_HINT

## Files
- `~/.hermes/hermes-agent/gateway/run_inbound.py`

_Importance: 2 · Confidence: 1_
