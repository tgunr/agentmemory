---
type: file_edit
title: Refactor BTT status update mechanism
description: Replacing MCP variable API with plain text file polling
resource: agentmemory://observation/obs_mtlrnzqd_b6310811a4f7
tags: ["BetterTouchTool (BTT)", "MCP (Model Context Protocol)", "File-based IPC", "JSON-RPC", "file_edit"]
timestamp: 2026-09-03T16:55:56.574373+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 6
confidence: 1
---
# Summary

The script was refactored to use a simpler and more robust file-based status update mechanism. Instead of making JSON-RPC calls via the BTT MCP server, the script now writes status information to a local file that BTT can poll directly.

## Facts
- Replaced `set_btt_variable` function with `write_status_file`.
- The new method writes to `STATUS_FILE` for BetterTouchTool (BTT) to poll via a Shell Script menu bar item.
- This change bypasses the BTT MCP variable API which is not exposed to configured assistants.

## Concepts
- BetterTouchTool (BTT)
- MCP (Model Context Protocol)
- File-based IPC
- JSON-RPC

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`

_Importance: 6 · Confidence: 1_
