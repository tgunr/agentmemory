---
type: FileRead
title: Read prompt_voice.py contract model fields
description: Lines 40-53 of /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py
resource: agentmemory://observation/obs_muokmhfk_f99d980bde45
tags: ["Pydantic model field exclusion", "wire protocol contract", "hosted-room / bot-relay handler injection", "fileread"]
timestamp: 2026-09-30T20:41:49.757870+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 3
confidence: 1
---
# Summary

Read a slice of the prompt_voice.py Pydantic contract file showing truncation configuration fields and internal-only fields marked with exclude=True. These internal fields (hosted_task, turn_author, hosted_terminal_callback) are injected by hosted-room/bot-relay handlers and never accepted from clients, indicating a server-side wire-protocol boundary. The read was truncated, with 537 total lines remaining.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py
- Read lines 40-53 of 537 total lines; file size 18312 bytes; truncated response
- Truncation-related fields: truncate_before_user_ordinal, truncate_before_row_id, truncate_before_message_id, confirm_truncate, confirm_empty_truncate, rebind_survivor_row_ids
- Internal in-process-only fields excluded from wire: hosted_task (_hosted_task), turn_author (_turn_author), hosted_terminal_callback (_hosted_terminal_callback), all with exclude=True
- Comment notes _turn_author is injected by hosted-room/bot-relay handlers, never accepted from client; client dict answers 4124

## Concepts
- Pydantic model field exclusion
- wire protocol contract
- hosted-room / bot-relay handler injection

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`

_Importance: 3 · Confidence: 1_
