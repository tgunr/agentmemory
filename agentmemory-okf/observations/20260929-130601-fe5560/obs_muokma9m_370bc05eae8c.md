---
type: CommandRun
title: Discovered PromptSubmitResult contract class in tui_gateway
description: grep search found class definition and prompt.submit method binding
resource: agentmemory://observation/obs_muokma9m_370bc05eae8c
tags: ["PromptSubmitResult", "tui_gateway contracts", "prompt.submit RPC method", "voice_stopped", "commandrun"]
timestamp: 2026-09-30T20:41:40.472234+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

A code execution search located the PromptSubmitResult contract class in the tui_gateway contracts module. The class defines the result schema for the prompt.submit RPC method, including row id tracking for accepted input and turn isolation flags. This establishes the contract interface for sending user turns to live sessions.

## Facts
- Class PromptSubmitResult defined in /Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py at line 61
- PromptSubmitResult extends Result with fields: status, voice_stopped, user_row_id, survivor_user_row_ids, survivor_row_id_map, turn_isolation
- Method binding at line 76 maps prompt.submit with params=PromptSubmitParams and result=PromptSubmitResult
- Status field is absent only on typed-stop-phrase reply (voice_stopped)

## Concepts
- PromptSubmitResult
- tui_gateway contracts
- prompt.submit RPC method
- voice_stopped

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`

_Importance: 4 · Confidence: 1_
