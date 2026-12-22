---
type: Observation
title: Memory replace rejected: exceeds 4,096 char limit
description: post_tool_call memory hook attempted to update Hermes context-length guidance
resource: agentmemory://observation/obs_mt7a1jfu_7eabfac8aa6f
tags: ["memory size limit", "Hermes LLM context window requirement", "TurboQuant-MLX serve_vlm", "context_length configuration", "observation"]
timestamp: 2026-08-24T13:33:49.087867+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 4
confidence: 1
---
# Summary

A memory edit intended to refine Hermes local model context requirements was rejected because the resulting memory would exceed the 4,096 character cap. The replacement text expands on TurboQuant-MLX context underreporting and the 27B vs 14B compatibility distinction. The batch must be shortened before the update can succeed.

## Facts
- Memory replace operation targeted text about Hermes needing context window > 65K tokens
- New text adds detail: TurboQuant-MLX serve_vlm on :8083 underreports context; true 27B window is 262144 per config.json; fix is model.context_length: 262144 in turboquant provider block
- 14B model caps at 32768 and cannot satisfy Hermes; /tq14 always fails gate, /tq27 is only Hermes-compatible local TQ option
- /tq14 and /tq27 are Hermes quick_commands implemented via tq_switch.sh, swapping which serve is live on a 32GB Mac
- Operation failed: memory would reach 4,410/4,096 chars, over the limit
- Error instructs to remove or shorten entries in the same batch before retrying

## Concepts
- memory size limit
- Hermes LLM context window requirement
- TurboQuant-MLX serve_vlm
- context_length configuration

## Files
- `memory`

_Importance: 4 · Confidence: 1_
