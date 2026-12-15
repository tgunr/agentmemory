---
type: CommandRun
title: Hermes gateway restart failed
description: Attempted to restart the free gateway via terminal
resource: agentmemory://observation/obs_mxnskpxc_f71bb21479cb
tags: ["hermes gateway", "process interruption", "mixed sys.modules", "gateway restart", "commandrun"]
timestamp: 2026-12-14T21:35:45.216388+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 5
confidence: 1
---
# Summary

An attempt to restart the Hermes gateway to resolve mixed module states was interrupted during execution. The command was flagged because it kills running agents, and the interruption resulted in exit code 130.

## Facts
- Command: hermes -p free gateway restart --yes 2&>1
- Exit code 130 indicates the command was interrupted (SIGINT)
- The system warned that a previous update left mixed sys.modules active
- The restart would have interrupted 1 live session: chat turn agent:free:local:dm:local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6 (pid 34487)

## Concepts
- hermes gateway
- process interruption
- mixed sys.modules
- gateway restart

## Files
- `N/A`

_Importance: 5 · Confidence: 1_
