---
type: Error
title: Memory update rejected — 4,241/4,096 char limit exceeded
description: post_tool_call memory hook batch of remove + replace failed
resource: agentmemory://observation/obs_mt7a1q7h_ddc8834b5fad
tags: ["Hermes LLM context window requirement", "TurboQuant-MLX model.context_length", "memory store capacity limit", "error"]
timestamp: 2026-08-24T13:33:57.863897+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

A memory edit batch was rejected by the memory engine because the resulting store would exceed the 4,096 character cap. The rejected replace operation documented that Hermes requires > 64K context, that TurboQuant-MLX underreports its advertised context length, and that only the 27B variant (262144 window) is Hermes-compatible locally, while the 14B is hard-capped at 32K. The user must remove or shorten existing entries before retrying.

## Facts
- Memory batch rejected: applying remove + replace would leave store at 4,241 chars over the 4,096 limit
- Remove op targeted apple-mcp email triage cron note about locked-screen cron failure
- Replace op updated Hermes context guidance: TurboQuant-MLX (serve_vlm :8083) underreports context; fix is model.context_length: 262144 in the turboquant provider block
- Qwen2.5-Coder 14B natively caps at 32768 and cannot satisfy Hermes > 64K gate; /tq27 (27B, 262144 window) is the only Hermes-compatible local TurboQuant option
- /tq14 and /tq27 are Hermes quick_commands implemented via tq_switch.sh; 32GB RAM holds only one model at a time

## Concepts
- Hermes LLM context window requirement
- TurboQuant-MLX model.context_length
- memory store capacity limit

_Importance: 5 · Confidence: 1_
