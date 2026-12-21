---
type: CommandRun
title: Validated tq_switch.sh syntax and probed 14B model endpoint
description: Local turboquant MLX gateway on 127.0.0.1:8000
resource: agentmemory://observation/obs_mtbdkmki_d01c4fb7071e
tags: ["bash -n syntax validation", "OpenAI-compatible /v1/chat/completions API", "MLX local LLM inference", "model routing / default_model config", "4-bit quantized model (turboquant)", "finish_reason length truncation", "commandrun"]
timestamp: 2026-08-27T10:23:43.164942+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 5
confidence: 1
---
# Summary

A diagnostic check confirmed the model-switch script is syntactically valid and that the active model marker plus the global gateway config both point to qwen3-14b-tq4. The live inference test proved the endpoint is reachable and serving that model, though the result was truncated to a 3-token completion ending in "length". This matters for distinguishing genuine 14B output limits from configuration or token-budget misconfiguration.

## Facts
- `bash -n /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh` passed with no syntax errors (OK syntactically).
- `/Users/davec/.hermes/turboquant-current-model` contains `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`.
- `/Users/davec/.hermes/config.yaml` shows `provider: turboquant` and multiple `default_model` entries: line 11 `gemma4:12b-mlx`, line 73 `system`, line 81 `llama3.2:3b`, line 99 `kilo-auto/efficient`, line 112 `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`; also `- provider: kilocode` at line 123.
- A curl POST to `http://127.0.0.1:8000/v1/chat/completions` with model `qwen3-14b-tq4` and max_tokens 3 returned exit 0; usage was 14 prompt / 3 completion / 17 total tokens with 3 cached tokens.
- Response had `finish_reason: "length"` and message body containing only reasoning text "\n\nOkay" (no user-visible content), indicating the 14B model responded but was cut off at the tiny token budget.

## Concepts
- bash -n syntax validation
- OpenAI-compatible /v1/chat/completions API
- MLX local LLM inference
- model routing / default_model config
- 4-bit quantized model (turboquant)
- finish_reason length truncation

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/turboquant-current-model`
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
