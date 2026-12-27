---
type: CommandRun
title: Inspected TUI status and usage contract symbols
description: Grepped tui_gateway/server.py and contracts/common.py for status-related definitions
resource: agentmemory://observation/obs_mu9i8g2w_a51a3bb5eb60
tags: ["TUI gateway", "status bar", "context usage", "wire contracts", "OpenModel", "commandrun"]
timestamp: 2026-09-20T07:38:22.949190+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

The command searched for status, context percentage, average TPS, and contract symbols across the TUI gateway. It located relevant status helper functions in server.py and the corresponding wire contract models in common.py, providing entry points for tracing status payload behavior.

## Facts
- tui_gateway/server.py defines _status_update at line 772
- tui_gateway/server.py defines _coerce_statusbar at line 1702
- tui_gateway/server.py references avg_tps at line 1944
- tui_gateway/server.py defines _session_live_status at line 2631
- tui_gateway/contracts/common.py defines Usage with context_percent at line 31
- tui_gateway/contracts/common.py defines McpServerStatus at line 54, SubagentStatus at line 146, and StatusResult at line 208
- No StatusPayload symbol was returned by this grep

## Concepts
- TUI gateway
- status bar
- context usage
- wire contracts
- OpenModel

## Files
- `tui_gateway/server.py`
- `tui_gateway/contracts/common.py`

_Importance: 3 · Confidence: 1_
