---
type: FileRead
title: Read prompt voice contract lines 48-77
description: prompt_voice.py showing PromptSubmitStatus, PromptSubmitResult, and prompt.submit method registration
resource: agentmemory://observation/obs_muokmdvx_7148b67adb23
tags: ["Pydantic models", "Wire protocol contracts", "RPC method registration", "fileread"]
timestamp: 2026-09-30T20:41:45.162760+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 2
confidence: 1
---
# Summary

Read the prompt voice contract file to inspect the wire schema for user turn submission. The excerpt reveals the PromptSubmitStatus enum and PromptSubmitResult Pydantic model used for the prompt.submit RPC method, including row tracking and turn isolation fields. The file is larger than the read window, so continuation requires offset=78.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py
- File is 537 lines, 18312 bytes; read offset=48 limit=30 showing lines 48-77
- PromptSubmitStatus enum values: streaming, queued, steered, redirected
- PromptSubmitResult fields: status, voice_stopped, user_row_id, survivor_user_row_ids, survivor_row_id_map, turn_isolation
- method(\"prompt.submit\", ...) registered with PromptSubmitParams and PromptSubmitResult
- Read was truncated; hint suggests offset=78 to continue

## Concepts
- Pydantic models
- Wire protocol contracts
- RPC method registration

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`

_Importance: 2 · Confidence: 1_
