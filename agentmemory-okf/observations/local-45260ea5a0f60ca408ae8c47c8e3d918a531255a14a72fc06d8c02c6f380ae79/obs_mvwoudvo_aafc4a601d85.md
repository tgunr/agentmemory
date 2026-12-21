---
type: CommandRun
title: grep cwd.set/workspace.move in Hermes logs
description: Searched ~/.hermes/logs/agent.log and gateway.log for session.cwd.set usage
resource: agentmemory://observation/obs_mvwoudvo_aafc4a601d85
tags: ["Hermes backend capabilities", "session.cwd.set", "local platform session", "commandrun"]
timestamp: 2026-10-31T17:41:48.608016+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 4
confidence: 1
---
# Summary

A terminal grep searched Hermes logs for cwd.set or workspace.move references and found that the local Hermes backend does not provide the session.cwd.set capability. Errors appeared in both agent.log and gateway.log at 12:37:58 on 2026-10-31 during an inbound message for session local-45260ea..., indicating a missing backend capability rather than a code issue.

## Facts
- Command: grep -n "cwd.set\|workspace.move" ~/.hermes/logs/agent.log | tail -5; grep -rn "cwd.set\|workspace.move" ~/.hermes/logs/gateway.log
- agent.log line 10515: gateway.run inbound message error "This Hermes backend does not provide session.cwd.set, so that was not d..." for session local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
- agent.log line 10517: agent.turn_context logged same error for model kilo-auto/efficient on local platform
- gateway.log line 15381: identical error entry at 2026-10-31 12:37:58,277
- User uid:501, chat local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79, platform local

## Concepts
- Hermes backend capabilities
- session.cwd.set
- local platform session

## Files
- `~/.hermes/logs/agent.log`
- `~/.hermes/logs/gateway.log`

_Importance: 4 · Confidence: 1_
