---
type: CommandRun
title: Audit Hermes state.db for near-empty and trivial sessions
description: SQLite queries against ~/.hermes/state.db sessions table
resource: agentmemory://observation/obs_muux047m_d845b97cd75e
tags: ["session archiving", "SQLite audit", "Hermes state.db", "cron session cleanup", "commandrun"]
timestamp: 2026-10-05T07:14:58.255946+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

Queried the Hermes state database to identify live sessions eligible for archiving: near-empty sessions (<3 messages) and trivial cron runs (≤2 API calls). Found 54 trivial cron runs plus 25 candidate sessions, while confirming high-value interactive sessions with hundreds of messages should be retained.

## Facts
- 25 live sessions with message_count < 3 listed as archive candidates, including cron mirror runs and trivial 0-2 message sessions
- 54 live cron sessions with api_call_count <= 2 counted as trivial cron runs
- Top interactive keepers by message count include DXF QuickLook (823 msgs), shell command execution (259), PrusaSlicer plugin guide (254), G-code duplication (230), rate limiting diagnosis (209)
- Several near-empty sessions tied to DXF/PNG/SVG classification dev work and image preprocessing training batches
- Output truncated during interactive keepers list

## Concepts
- session archiving
- SQLite audit
- Hermes state.db
- cron session cleanup

## Files
- `~/.hermes/state.db`

_Importance: 4 · Confidence: 1_
