---
type: FileRead
title: Read server.py inflight turn snapshot and error emission logic
description: Lines 7260-7339 of tui_gateway/server.py
resource: agentmemory://observation/obs_msacmy5s_4a8b55ff46f0
tags: ["inflight turn snapshot", "terminal error frame emission", "queued prompt persistence", "session resume recovery", "fileread"]
timestamp: 2026-08-01T12:30:03.372258+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

Read a section of the TUI gateway server implementing session state projection for resumable turns. The code captures inflight turn snapshots (including corrections and error semantics), emits terminal error frames for failed turns, and preserves queued prompts across reconnects so accepted user input is not lost during session recovery.

## Facts
- Read file /Users/davec/.hermes/hermes-agent/tui_gateway/server.py at offset 7260, limit 80
- File is 13527 lines, 554711 bytes, read was truncated
- _inflight_snapshot builds a dict from session["inflight_turn"] including user, assistant, streaming, corrections, error, status, recoverable
- _emit_terminal_turn_error closes a failed turn with a terminal message.complete frame carrying status "error", partial flag, rendered text, usage, and recoverable=True
- _queued_prompt_snapshot returns the accepted next-turn prompt text from session["queued_prompt"] without its transport handle
- Functions called: _fail_inflight_turn, _retire_turn_marker, _get_usage, _emit, _inflight_text, render_message

## Concepts
- inflight turn snapshot
- terminal error frame emission
- queued prompt persistence
- session resume recovery

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`

_Importance: 5 · Confidence: 1_
