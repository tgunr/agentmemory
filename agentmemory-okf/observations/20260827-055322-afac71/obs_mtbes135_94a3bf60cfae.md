---
type: discovery
title: Serve 88060 is launchd job com.turboquant.serve; tq_switch.sh architecture
description: Post-tool check of process supervision and model-switch script structure
resource: agentmemory://observation/obs_mtbes135_94a3bf60cfae
tags: ["launchd job management (launchctl list, kickstart -k, plist unload)", "TurboQuant-MLX model switching (8B/14B/27B, TQ4 quantization)", "Hermes gateway profile config model: block editing", "unified memory constraint / single active model", "Ollama coexistence and teardown for RAM", "discovery"]
timestamp: 2026-08-27T10:57:28.189639+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 5
confidence: 1
---
# Summary

A post-tool check confirmed that the TurboQuant serve process (PID 88060) is supervised by launchd under the com.turboquant.serve job (PPID 1), and that tq_switch.sh implements a memory-aware single-model-at-a-time switch on port 8000 by editing Hermes config and restarting the gateway. This documents the deployment/supervision model for the local MLX inference stack and its Hermes gateway integration.

## Facts
- PID 88060 (comm: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python) has PPID 1 and appears in launchctl list as "88060 -15 com.turboquant.serve", i.e. supervised by launchd, not by the shell
- tq_switch.sh is a unified switch for 8B/14B/27B TQ4 models all on port 8000; 27B uses turboquant_mlx.serve_vlm, 8B/14B use turboquant_mlx.serve
- Model dirs: qwen3-8b-tq4, qwen3-14b-tq4, Qwen3.8-27B-tq4-g64 under /Users/davec/MCP_Local/turboquant-mlx-work/ (27B under /Users/davec/MCP_Local/turboquant-mlx/)
- Switching rewrites the active profile's model: block via model_edit.py and bounce-restarts the gateway with launchctl kickstart -k so it re-reads config without manual /reset; default profile resolves from global config.yaml, not profiles/<name>/ sub-config
- Script paths: VENV=/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python; PY=/Users/davec/.hermes/hermes-agent/.venv/bin/python; LA=/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist; OLLA_LA=/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist; MARKER=/Users/davec/.hermes/turboquant-current-model
- Gateway plists checked by detect_gateway: ai.hermes.gateway-ollama then ai.hermes.gateway via launchctl; PROFILE_CFG=/Users/davec/.hermes/config.yaml; MODEL_EDIT=/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py
- Model-switch commands (/tq08, /tq14, /tq27) tear down Ollama to free RAM; /tq-stop only unloads the TQ model and unloads its launchd plist, leaving Ollama running

## Concepts
- launchd job management (launchctl list, kickstart -k, plist unload)
- TurboQuant-MLX model switching (8B/14B/27B, TQ4 quantization)
- Hermes gateway profile config model: block editing
- unified memory constraint / single active model
- Ollama coexistence and teardown for RAM

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`
- `/Users/davec/Library/LaunchAgents/com.turboquant.serve.plist`
- `/Users/davec/Library/LaunchAgents/net.polymicro.ollama.plist`
- `/Users/davec/.hermes/turboquant-current-model`

_Importance: 5 · Confidence: 1_
