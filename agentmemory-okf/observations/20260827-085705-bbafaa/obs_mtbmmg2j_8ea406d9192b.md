---
type: CommandRun
title: Inspect TurboQuant MLX servers and tq_switch.sh model switcher
description: Terminal command checked running LLM servers, model switch script, and Hermes config
resource: agentmemory://observation/obs_mtbmmg2j_8ea406d9192b
tags: ["TurboQuant MLX model serving", "Ollama llama-server", "Hermes config model switching", "launchd launch agents", "unified memory model management", "commandrun"]
timestamp: 2026-08-27T14:37:04.599489+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 6
confidence: 1
---
# Summary

An inspection command revealed two TurboQuant MLX serve instances already running on port 8000 with the 8B model, alongside Ollama serving a separate model on port 58012. The tq_switch.sh script manages switching between 8B/14B/27B quantized models on port 8000, coordinating Hermes config updates via model_edit.py, gateway restarts via launchctl, and Ollama teardown to manage unified memory on a 32 GB Mac.

## Facts
- Two turboquant_mlx.serve processes running on port 8000 with model qwen3-8b-tq4 at /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Ollama llama-server running on port 58012 with offline mode, 40960 context, chatml template
- ollama serve process running as launch agent net.polymicro.ollama.plist
- tq_switch.sh switches between 8B, 14B, and 27B TQ4 models, all served on port 8000 via turboquant_mlx.serve
- Model switch also rewrites Hermes active profile model: block via model_edit.py and restarts gateway with launchctl kickstart -k
- Switching to a local TQ model tears down Ollama to free unified memory; tq-stop leaves Ollama running
- Model paths: qwen3-8b-tq4, qwen3-14b-tq4, Qwen3.8-27B-tq4-g64
- Gateway plist detection checks ai.hermes.gateway-ollama and ai.hermes.gateway launch agents

## Concepts
- TurboQuant MLX model serving
- Ollama llama-server
- Hermes config model switching
- launchd launch agents
- unified memory model management

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`

_Importance: 6 · Confidence: 1_
