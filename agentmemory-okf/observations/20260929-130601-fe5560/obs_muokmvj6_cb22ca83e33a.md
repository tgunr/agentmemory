---
type: file_edit
title: Add bang shell mode fields to PromptSubmitResult
description: tui_gateway/contracts/prompt_voice.py
resource: agentmemory://observation/obs_muokmvj6_cb22ca83e33a
tags: ["Bang shell mode", "PromptSubmitResult", "Data contract field addition", "tui_gateway", "file_edit"]
timestamp: 2026-09-30T20:42:08.030271+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

A patch added two new optional fields, ``bang`` and ``bang_exit``, to the ``PromptSubmitResult`` data contract in prompt_voice.py. These fields support "bang shell mode" where a submit is a ``!<command>`` executed directly, with ``bang_exit`` capturing the command's exit code while the actual answer arrives through streamed message frames. The edit was applied successfully with no lint errors.

## Facts
- Added ``bang`` field (bool | None = None) to PromptSubmitResult class
- Added ``bang_exit`` field (int | None = None) to PromptSubmitResult class
- Fields indicate a submit was a ``!<command>`` executed directly (bang shell mode)
- bang_exit stores the command's exit code; real answer arrives via streamed message.* frames
- Patch applied successfully; lint status ok

## Concepts
- Bang shell mode
- PromptSubmitResult
- Data contract field addition
- tui_gateway

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`

_Importance: 5 · Confidence: 1_
