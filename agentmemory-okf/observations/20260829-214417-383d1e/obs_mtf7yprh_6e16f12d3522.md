---
type: CommandRun
title: Terminal command blocked: searching for complete.slash handler
description: Agent attempted grep for complete.slash in hermes-agent TUI gateway code
resource: agentmemory://observation/obs_mtf7yprh_6e16f12d3522
tags: ["command blocklist", "inline command payload limit", "complete.slash handler lookup", "commandrun"]
timestamp: 2026-08-30T02:57:47.498704+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

The agent tried to execute a grep command to locate the complete.slash handler in the hermes-agent TUI gateway code, but the command was blocked by the agent's command parser due to being on the unconditional blocklist. The blocked script was saved to a cache file for external execution. No code was read or modified.

## Facts
- Command was run via terminal tool with cwd ~/.hermes
- Command searched hermes-agent/tui_gateway/*.py for complete.slash, complete_slash, or @method("complete
- Command also searched all hermes-agent *.py files for complete.slash
- Exit code: -1, status: blocked
- Block reason: unconditional blocklist for oversized/unparseable inline command payloads
- Blocked script saved to /Users/davec/.hermes/cache/blocked-scripts/blocked-1788058667-b1bfb4b2.sh
- Recovery: run the saved script externally via terminal(command="bash /Users/davec/.hermes/cache/blocked-scripts/blocked-1788058667-b1bfb4b2.sh")

## Concepts
- command blocklist
- inline command payload limit
- complete.slash handler lookup

## Files
- `/Users/davec/.hermes/cache/blocked-scripts/blocked-1788058667-b1bfb4b2.sh`
- `hermes-agent/tui_gateway/*.py`

_Importance: 3 · Confidence: 1_
