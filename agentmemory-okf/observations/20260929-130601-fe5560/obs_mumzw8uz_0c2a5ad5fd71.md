---
type: FileRead
title: Read prompt_voice.py contract
description: Examining the schema for prompt submission and voice control methods
resource: agentmemory://observation/obs_mumzw8uz_0c2a5ad5fd71
tags: ["Pydantic models", "Wire protocols", "Message truncation", "Voice control", "Session scoping", "fileread"]
timestamp: 2026-09-29T18:13:47.095516+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The file defines the data structures for the `prompt.submit` method, handling both text and voice-based user inputs. It manages complex state transitions such as message truncation, queueing, and session-scoped profiling.

## Facts
- Defines PromptSubmitParams which includes text, surface (hud, voice-live), and truncation controls.
- Truncation logic supports truncate_before_row_id, truncate_before_message_id, and truncate_before_user_ordinal.
- PromptSubmitStatus includes streaming, queued, steered, and redirected states.
- Includes internal fields like _hosted_task and _turn_author that are excluded from the wire.

## Concepts
- Pydantic models
- Wire protocols
- Message truncation
- Voice control
- Session scoping

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`

_Importance: 4 · Confidence: 1_
