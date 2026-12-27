---
type: FileRead
title: Read methods_prompt.py lines 150-221
description: TUI gateway prompt methods: reactions, voice stop, hosted room validation
resource: agentmemory://observation/obs_mumzseez_eb601d5fc9aa
tags: ["voice chat stop phrase handling", "hosted room turn proof validation", "legacy group fence error", "TUI gateway prompt methods", "fileread"]
timestamp: 2026-09-29T18:10:47.670383+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Read lines 150-221 of methods_prompt.py covering pending reaction note formatting, typed stop phrase handling that terminates voice chat server-side, hosted room turn proof validation with error code 4120, and legacy group fencing logic for older Desktop builds. This reveals the server-side choke points for voice stop phrases and hosted room access control in the TUI gateway.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py
- Lines 150-164 format pending reaction notes, truncating snippets to 120 chars with ellipsis
- _typed_stop_phrase_response ends voice chat when a bare stop phrase is typed while backend voice mode is on (PR #73106)
- _hosted_submit_error validates hosted-room turn proof using _HOSTED_TASK_FIELDS and returns error 4120 on invalid sessions
- _legacy_group_fence_error fences direct prompts into hosted rooms for older Desktop builds using Group: title prefix

## Concepts
- voice chat stop phrase handling
- hosted room turn proof validation
- legacy group fence error
- TUI gateway prompt methods

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`

_Importance: 3 · Confidence: 1_
