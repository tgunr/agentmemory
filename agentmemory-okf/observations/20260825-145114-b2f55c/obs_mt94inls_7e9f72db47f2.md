---
type: CommandRun
title: Check TQ4 model disk sizes and Ollama/turboquant config references
description: Verified 8.4G 14B TQ4 and 15G 27B TQ4 models plus profile defaults on the mini runtime
resource: agentmemory://observation/obs_mt94inls_7e9f72db47f2
tags: ["TurboQuant MLX quantization", "TQ4 / TQ8 quantized model artifacts", "Ollama OpenAI-compatible API base_url", "YaRN context extension", "Hermes gateway plists and launchctl", "multi-mac Hermes topology (pro viewer / mini runtime)", "context_length vs max_position_embeddings", "commandrun"]
timestamp: 2026-08-25T20:34:42.300792+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Inspection confirmed the on-disk footprint of both TurboQuant-quantized models and traced how the ollama profile defaults to the 14B TQ4 checkpoint at localhost:8000. The memory file records the rationale for swapping in Qwen3-14B-TQ4 (128K context vs the old 32K cap) and the 27B model's 256K window plus the serve_vlm underreporting workaround. This matters because model size, provider port mapping, and gateway plist activation determine which backend answers /tq14 vs /tq27 requests.

## Facts
- /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 occupies 8.4G on disk
- /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 occupies 15G on disk
- /Users/davec/.hermes/profiles/ollama/config.yaml sets base_url http://localhost:8000/v1 with default model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4 (lines 3-4, 36, 51, 59-61, 64, 214, 248-249)
- MEMORY.md line 11 states /tq14 was previously wired to Qwen2.5-Coder-14B (32K hard cap, failed gate) and is replaced by Qwen/Qwen3-14B-TQ4 (128K native, YaRN factor 4.0, non-gated Apache 2.0, converted with --streaming on 32GB)
- MEMORY.md line 11 states /tq27 = Qwen3.8-27B-tq4-g64 with 256K true window; TurboQuant serve_vlm underreports 32768 so context_length must be set to 262144
- MEMORY.md line 11 states turboquant provider ports :8080=14B and :8083=27B via LaunchAgent, with tq_switch.sh at MCP_Local/turboquant-mlx-work/; must verify max_position_embeddings > 65K
- MEMORY.md line 1 documents Hermes 2-Mac topology: viewer=pro.local GUI, AGENT RUNTIME (models, ~/.hermes, gateway, MCP, cua-driver) on mini.local 32GB; gateway plists ai.hermes.gateway (default) and ai.hermes.gateway-ollama (ACTIVE profile for /tq14,/tq27), running from hermes-agent/.venv/bin/python; hermes computer-use install must target that venv ON MINI; restart mini gateway via launchctl on mini

## Concepts
- TurboQuant MLX quantization
- TQ4 / TQ8 quantized model artifacts
- Ollama OpenAI-compatible API base_url
- YaRN context extension
- Hermes gateway plists and launchctl
- multi-mac Hermes topology (pro viewer / mini runtime)
- context_length vs max_position_embeddings

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/.hermes/memories/MEMORY.md`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64`

_Importance: 5 · Confidence: 1_
