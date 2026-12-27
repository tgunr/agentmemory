---
type: FileRead
title: Read typed stop phrase handler in methods_prompt.py
description: Lines 169-198 of 1277 in TUI gateway methods prompt file
resource: agentmemory://observation/obs_mun05wny_b2fbb59cc504
tags: ["voice mode stop phrase", "typed stop phrase handling", "voice chat termination", "TUI submit choke point", "fileread"]
timestamp: 2026-09-29T18:21:17.848465+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Read lines 169-198 of methods_prompt.py, revealing the typed stop phrase handler that terminates voice chat server-side when a user types a stop phrase while backend voice mode is on. The function acts as a single choke point for all TUI submits, distinct from desktop voice which handles typed stops client-side. The read also captured the start of hosted submit error validation.

## Facts
- Function _typed_stop_phrase_response(rid, text) ends voice chat when a bare stop phrase is typed while backend voice mode is active
- Returns None for non-strings or when voice mode is disabled; validates via is_voice_stop_phrase from tools.voice_mode_transcript
- Calls _end_voice_chat(stop_loop=True, stop_tts=True), emits voice.transcript with stop_phrase=True and typed=True
- Returns _ok(rid, {"voice_stopped": True}) on success; described as the ONE server-side choke point for typed stop phrases (PR #73106)
- Constant _HOSTED_TASK_FIELDS defined at line 190; _hosted_submit_error begins at line 193 validating hosted-room turn proof
- File is 66417 bytes, total 1277 lines, read was truncated (offset=169, limit=30)

## Concepts
- voice mode stop phrase
- typed stop phrase handling
- voice chat termination
- TUI submit choke point

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 5 · Confidence: 1_
