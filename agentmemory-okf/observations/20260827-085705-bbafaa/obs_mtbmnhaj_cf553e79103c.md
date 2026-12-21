---
type: CommandRun
title: Inspect Hermes gateway launchd plist, config routing, and ollama profile
description: Diagnostic check of launchd services, Hermes config.yaml, profile config, and model_edit.py format
resource: agentmemory://observation/obs_mtbmnhaj_cf553e79103c
tags: ["Hermes agent gateway", "launchd LaunchAgent plist", "Ollama provider profile", "config.yaml model routing", "TurboQuant MLX quantized models", "model_edit.py", "commandrun"]
timestamp: 2026-08-27T14:37:52.840975+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The command checked which Hermes gateway process is active under launchd and whether the ollama gateway plist passes a profile argument. It then inspected global config routing for Ollama and TurboQuant providers and confirmed the ollama profile directory and backup config. The output was truncated before the model_edit.py format details were visible.

## Facts
- launchctl list shows ai.hermes.gateway running as PID 4454, alongside ai.hermes.webui (PID 1292), ai.hermes.webui-watchdog, com.davec.hermes.gitautocommit, and an application.com.nousresearch.hermes process.
- /Users/davec/Library/LaunchAgents/ai.hermes.gateway-ollama.plist runs the hermes-agent venv python with ProgramArguments including --profile ollama followed by gateway.
- Global /Users/davec/.hermes/config.yaml sets default model provider nous with base_url https://inference-api.nousresearch.com/v1 and ollama_num_ctx 65536.
- Config defines ollama-launch with api http://127.0.0.1:11434/v1 and default_model gemma4:12b-mlx, and turboquant with api http://127.0.0.1:8000/v1 and default_model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4.
- turboquant model entries include /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64, /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4, and /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4.
- Additional routing includes kilocode kilo-auto/free, openrouter tencent/hy3:free, kilocode stepfun/step-3.7-flash:free, cloud_provider browser-use, apple-fm/system, and localhost:8001/v1 with context_length 128000.
- Profile directory /Users/davec/.hermes/profiles/ollama exists with config.yaml (26113 bytes), .env (24258 bytes), gateway_state.json, gateway-starts.log, and backup config.yaml.bak-20260827-061040.
- model_edit.py at /Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py was targeted for inspection but its content did not appear in the truncated output.

## Concepts
- Hermes agent gateway
- launchd LaunchAgent plist
- Ollama provider profile
- config.yaml model routing
- TurboQuant MLX quantized models
- model_edit.py

## Files
- `/Users/davec/Library/LaunchAgents/ai.hermes.gateway-ollama.plist`
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/`
- `/Users/davec/MCP_Local/turboquant-mlx-work/model_edit.py`

_Importance: 5 · Confidence: 1_
