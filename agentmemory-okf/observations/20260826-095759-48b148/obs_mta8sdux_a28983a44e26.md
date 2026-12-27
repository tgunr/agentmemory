---
type: Observation
title: Memory updated: TurboQuant/Ollama/Hermes gateway operational notes
description: Verified gateway reads global config; Ollama independent of TQ serve
resource: agentmemory://observation/obs_mta8sdux_a28983a44e26
tags: ["TurboQuant", "Hermes gateway", "Ollama", "launchctl", "model switching", "observation"]
timestamp: 2026-08-26T15:22:00.862466+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 8
confidence: 1
---
# Summary

Replaced the memory entry with expanded operational notes covering TurboQuant model commands, the verified fact that the live Hermes gateway reads the global config model block (requiring global edit plus user-domain launchctl kickstart), and Ollama's independent lifecycle where only tq_switch stop tears it down.

## Facts
- Hermes needs LLM context > 65K; local TurboQuant models: /tq14=qwen3-14b-tq4 (128K), /tq27=Qwen3.8-27B-tq4-g64 (256K, context_length 262144), /tq08=qwen3-8b-tq4 (128K)
- All TQ models serve on :8000 via /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh (model-agnostic LaunchAgent com.turboquant.serve); /tq-stop unloads and restores cloud
- Live gateway ai.hermes.gateway (no --profile flag) reads model/provider from GLOBAL ~/.hermes/config.yaml `model:` block, not profiles/<name>/
- /tq14 must edit GLOBAL config model: block (preserving ollama_num_ctx) then `launchctl kickstart -k user/$(id -u)/ai.hermes.gateway`; launchctl needs `user/` not `gui/` over SSH
- tq_switch.sh + model_edit.py implement the global config edit and gateway restart
- OLLAMA runs independently: `ollama serve` on :11434 via net.polymicro.ollama.plist + Ollama.app, not com.turboquant.serve
- tq_switch.sh `stop` calls tear_down_ollama() (pkill 'ollama serve' + Ollama.app binaries), but /tq14|/tq8|/tq27 do NOT kill Ollama (concurrent SillyTavern use)

## Concepts
- TurboQuant
- Hermes gateway
- Ollama
- launchctl
- model switching

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `~/.hermes/config.yaml`

_Importance: 8 · Confidence: 1_
