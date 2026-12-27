---
type: CommandRun
title: Retrieved Hermes model, agent, and compression config
description: Inspection of local Hermes runtime settings via hermes config get
resource: agentmemory://observation/obs_muqhukc9_65644a69dd41
tags: ["Hermes configuration", "model gateway", "agent runtime limits", "context compression", "reasoning effort", "commandrun"]
timestamp: 2026-10-02T04:59:40.278519+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

The command queried local Hermes settings for the model, agent runtime, and context compression policy. It succeeded and exposed the current gateway model, turn/timeout limits, retry/recovery behavior, and compression thresholds. This is useful for debugging token usage, agent runtime behavior, and summarization configuration.

## Facts
- Model config: provider kilocode, base_url https://api.kilo.ai/api/gateway, default model kilo-auto/efficient, ollama_num_ctx 65536.
- Agent config: max_turns 150, gateway_timeout 1800, api_max_retries 3, auto_recovery_cycles 5, reasoning_effort medium, tool_use_enforcement auto, verify_guidance true, empty_response_guard enabled with cost_threshold_usd 0.25.
- Compression config: enabled true, threshold 1.5, target_ratio 0.2, tail_mode lean, protect_last_n 20, protect_first_n 3, max_attempts 3, in_place true, model system, provider apple-fm.
- Command exited 0 with no error; all three config sections returned JSON.

## Concepts
- Hermes configuration
- model gateway
- agent runtime limits
- context compression
- reasoning effort

_Importance: 3 · Confidence: 1_
