---
type: Error
title: Memory replace action failed with unknown action error
description: post_tool_call on memory tool returned success: false
resource: agentmemory://observation/obs_mt7a0pfz_983191bd93ce
tags: ["memory tool", "Hermes context window", "TurboQuant-MLX", "context_length underreporting", "error"]
timestamp: 2026-08-24T13:33:10.180628+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

The memory replace operation failed because the tool reported an unknown action 'None' despite the request specifying "replace". The intended update would have appended details about TurboQuant-MLX underreporting its context window and the fix to set context_length to 262144 in the turboquant provider block. Since the replace failed, the memory store was not updated with this information.

## Facts
- Memory tool called with action "replace" targeting "memory" store
- Error returned: "Unknown action 'None'. Use: add, replace, remove"
- success: false
- Intended old_text: Hermes context window >65K requirement and Qwen2.5-Coder 32K limitation note
- Intended new_text: adds TurboQuant-MLX underreporting context (advertises no context_length, Hermes falls back to 32768), true window 262144 from config.json, fix = set model.context_length: 262144 in turboquant provider block (default + develop profiles), 14B caps at 32768 and cannot satisfy Hermes, /tq27 is only Hermes-compatible local option, /tq14 and /tq27 are Hermes quick_commands via tq_switch.sh

## Concepts
- memory tool
- Hermes context window
- TurboQuant-MLX
- context_length underreporting

_Importance: 5 · Confidence: 1_
