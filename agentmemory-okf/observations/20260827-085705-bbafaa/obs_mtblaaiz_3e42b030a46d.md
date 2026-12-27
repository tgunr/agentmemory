---
type: CommandRun
title: Python requests versions across environments and Ollama model check
description: Terminal diagnostic for three Python venvs and Ollama llama-server/API
resource: agentmemory://observation/obs_mtblaaiz_3e42b030a46d
tags: ["Python virtual environments", "requests library version checking", "Ollama API", "llama-server process monitoring", "commandrun"]
timestamp: 2026-08-27T13:59:37.929299+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 3
confidence: 1
---
# Summary

Verified requests library versions across three Python environments and probed Ollama's model server. Two environments run requests 2.33.0 while the turboquant-mlx venv runs 2.34.2; Ollama's llama-server at PID 68113 was not active and the API call returned license text rather than model details.

## Facts
- /opt/homebrew/Caskroom/miniconda/base/bin/python3 has requests 2.33.0
- /Users/davec/.hermes/hermes-agent/venv/bin/python has requests 2.33.0
- /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python has requests 2.34.2
- Ollama llama-server PID 68113 was not running (no ps output)
- Ollama /api/show qwen3:14b-128k returned license metadata starting with Apache License 2.0

## Concepts
- Python virtual environments
- requests library version checking
- Ollama API
- llama-server process monitoring

## Files
- `/opt/homebrew/Caskroom/miniconda/base/bin/python3`
- `/Users/davec/.hermes/hermes-agent/venv/bin/python`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`

_Importance: 3 · Confidence: 1_
