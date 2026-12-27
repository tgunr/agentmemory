---
type: Observation
title: Memory update: TurboQuant model routing and Hermes global gateway config
description: Replaced stale port/model notes with verified :8000 switching via global ~/.hermes/config.yaml; removed Apple Notes credential note
resource: agentmemory://observation/obs_mta7np0y_5e34c446158b
tags: ["TurboQuant KV cache quantization", "local LLM serving", "Hermes gateway config", "launchctl LaunchAgent", "model routing", "observation"]
timestamp: 2026-08-26T14:50:22.445972+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 8
confidence: 1
---
# Summary

A memory write replaced outdated notes about local TurboQuant models running on :8080/:8083 with a verified scheme where all models share port :8000 through tq_switch.sh and a marker-file LaunchAgent. The key correction is that the Hermes gateway ai.hermes.gateway reads model/provider from the global ~/.hermes/config.yaml model block, so switches must edit that global file and restart the gateway via launchctl kickstart with the user/ domain. A stale note about storing API keys in Apple Notes was also deleted.

## Facts
- Hermes requires LLM context > 65K.
- Local TurboQuant models: /tq14 = qwen3-14b-tq4 (128K), /tq27 = Qwen3.8-27B-tq4-g64 (256K, context_length 262144), /tq08 = qwen3-8b-tq4 (128K).
- All models serve on :8000 via tq_switch.sh; model-agnostic LaunchAgent com.turboquant.serve reads a marker file.
- /tq-stop unloads the local model and restores the cloud backend.
- Verified 2026-08-26: live gateway ai.hermes.gateway (no --profile flag) reads model/provider from the GLOBAL ~/.hermes/config.yaml model: block, not profiles/<name>/.
- Switching requires editing the GLOBAL config model: block (preserving ollama_num_ctx) then launchctl kickstart -k user/$(id -u)/ai.hermes.gateway; over SSH the launchctl domain must be user/, not gui/.
- tq_switch.sh and model_edit.py implement this global-config switching.
- Removed a stale memory note stating API keys/credentials are stored in Apple Notes (apple-mcp notes search operation with searchText=KEY_NAME).

## Concepts
- TurboQuant KV cache quantization
- local LLM serving
- Hermes gateway config
- launchctl LaunchAgent
- model routing

## Files
- `~/.hermes/config.yaml`

_Importance: 8 · Confidence: 1_
