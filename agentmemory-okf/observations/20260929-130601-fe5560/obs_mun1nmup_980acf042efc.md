---
type: CommandRun
title: Grep for _emit call sites in prompt_turn.py
description: Ran Python subprocess to find all _emit usages in the TUI gateway prompt turn module
resource: agentmemory://observation/obs_mun1nmup_980acf042efc
tags: ["event emission / pub-sub pattern", "turn lifecycle events", "TUI gateway prompt turn module", "commandrun"]
timestamp: 2026-09-29T19:03:04.559965+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A code search was performed to locate every call site of the internal `_emit` function in `prompt_turn.py`, revealing how the module surfaces turn lifecycle events (errors, status updates, message streaming, session info) to the TUI gateway. This matters because `_emit` is the central mechanism for propagating turn progress and failures to the frontend.

## Facts
- Executed `grep -n '_emit' /Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py` via Python subprocess
- Found 18 lines containing _emit references across the file
- _emit is called for events including: error, status.update (goal/loop), message.start/delta/interim/complete
- Line 132 emits an ownership refusal error; line 954 emits terminal turn error; line 1109 emits message.complete
- Line 733 assigns a session title callback that calls _emit

## Concepts
- event emission / pub-sub pattern
- turn lifecycle events
- TUI gateway prompt turn module

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`

_Importance: 4 · Confidence: 1_
