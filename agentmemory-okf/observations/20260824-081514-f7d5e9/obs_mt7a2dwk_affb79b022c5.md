---
type: CommandRun
title: Memory consolidation failed — Hermes context window update blocked
description: post_tool_call memory hook returned error after 4 retries
resource: agentmemory://observation/obs_mt7a2dwk_affb79b022c5
tags: ["memory consolidation", "LLM context window", "TurboQuant-MLX", "Hermes model compatibility", "commandrun"]
timestamp: 2026-08-24T13:34:28.574332+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

A memory write operation to update Hermes context window documentation failed after 4 consolidation attempts. The system instructed to stop retrying and leave memory unchanged. The intended update clarified that TurboQuant-MLX underreports context length, Qwen3.8-27B has a true 262144 token window, and only /tq27 is Hermes-compatible locally.

## Facts
- Memory operation attempted: remove + replace on memory target
- Error: "Memory consolidation failed 4 times this turn. Stop retrying memory calls — leave memory unchanged for now and continue with your reply to the user."
- Replacement content: Hermes needs context > 64K; TurboQuant-MLX serve_vlm :8083 underreports context (none advertised → Hermes assumes 32768 → below minimum 64,000)
- Qwen3.8-27B TRUE window = 262144 (config.json); fix: set model.context_length: 262144 in turboquant provider block (default + develop)
- Qwen 14B caps at 32768 and cannot work with Hermes locally; /tq14 always fails the gate; /tq27 is the only Hermes-compatible local TQ
- /tq14,/tq27 are quick_commands swapping the live serve (32GB holds one model)

## Concepts
- memory consolidation
- LLM context window
- TurboQuant-MLX
- Hermes model compatibility

## Files
- `memory`

_Importance: 5 · Confidence: 1_
