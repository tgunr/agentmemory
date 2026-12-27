---
type: CommandRun
title: Process and port inspection for hermes gateway and turboquant MLX
description: Verified gateway child process, PID 16636 on port 8000, and config port references
resource: agentmemory://observation/obs_mtbkwnl9_259f9f568d6e
tags: ["process inspection", "port configuration", "hermes gateway", "turboquant MLX model serving", "配置端口", "commandrun"]
timestamp: 2026-08-27T13:49:01.674349+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 5
confidence: 1
---
# Summary

Inspected system processes to confirm the hermes gateway child process under launchd PID 7804 and identified PID 16636 as the turboquant MLX model server listening on port 8000. Grepped the hermes config to verify port mappings, showing the api base_url points to 127.0.0.1:8000/v1, aligning the gateway with the running model server. This matters for understanding service topology and port configuration between hermes and turboquant MLX.

## Facts
- PID 7804 (launchd gateway) has one child: PID 7814 running hermes_cli gateway with --replace --external-supervisor
- PID 16636 is turboquant_mlx.serve serving qwen3-8b-tq4 model on 127.0.0.1:8000 with metal-cache-limit-gb 4
- Hermes config.yaml line 288 and 345 reference api base_url http://127.0.0.1:8000/v1
- Config also references AGENTMEMORY_URL on port 3111 and OLLAMA_HOST on port 11434
- Command exited with code 0 and no errors

## Concepts
- process inspection
- port configuration
- hermes gateway
- turboquant MLX model serving
- 配置端口

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/hermes-agent/.venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 5 · Confidence: 1_
