---
type: CommandRun
title: Extracted PromptSubmitResult class from voice contract
description: Ran grep on /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py
resource: agentmemory://observation/obs_mun14b6y_0c3372e58df4
tags: ["Pydantic dataclass contract", "JSON-RPC method registration", "voice prompt protocol", "commandrun"]
timestamp: 2026-09-29T18:48:02.982663+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Executed a Python snippet using subprocess grep to inspect the PromptSubmitResult and PromptSubmitPayload class definitions in the TUI gateway voice contract file. The output confirmed the PromptSubmitResult structure at lines 61-73, including row-id tracking fields for caching and turn isolation, and showed the JSON-RPC method registration for "prompt.submit" at line 76.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py
- class PromptSubmitResult(Result) defined at line 61
- Fields: status (PromptSubmitStatus | None), voice_stopped (bool | None), user_row_id (int | None), survivor_user_row_ids (list[int | None] | None), survivor_row_id_map (dict[str, int | None] | None), turn_isolation (bool | None)
- status is absent only on typed-stop-phrase reply (voice_stopped)
- Method "prompt.submit" registered at line 76 with params=PromptSubmitParams, result=PromptSubmitResult
- PromptSubmitPayload class search returned no output in the captured result

## Concepts
- Pydantic dataclass contract
- JSON-RPC method registration
- voice prompt protocol

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`

_Importance: 5 · Confidence: 1_
