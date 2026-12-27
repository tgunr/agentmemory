---
type: CommandRun
title: Hermes agent gateway health check on pve.local
description: SSH remote diagnostic of hermes processes, listening ports, and health endpoints
resource: agentmemory://observation/obs_mtkawzne_cf18fd40ed06
tags: ["SSH remote diagnostics", "Process and port monitoring", "Hermes agent / MCP watchdog", "Health check endpoints", "LLM inference (llamacpp, GGUF)", "commandrun"]
timestamp: 2026-09-02T16:19:16.727784+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A remote SSH diagnostic to pve.local confirmed the Hermes agent and its MCP watchdog subprocesses are running, and ports 9091 and 8080 are listening, but both proxy and llama /health endpoints are unreachable, indicating services are bound but not responding to health checks. Hermes status reports a valid environment with multiple API keys configured and a local GGUF model served via the custom llamacpp provider.

## Facts
- Hermes agent running on pve.local as PID 2736987 via /home/davec/.hermes/hermes-agent/venv/bin/python
- Multiple mcp_stdio_watchdog.py child processes spawned under hermes for standalone.mjs, docmost-mcp, desktop-commander, redmine-mcp-server, context7-mcp, brave-search, and sequential-thinking
- Hermes dashboard running on PID 2753876, host 0.0.0.0 port 9119
- Ports 127.0.0.1:9091 (proxy) and 127.0.0.1:8080 (llama) are LISTEN but /health endpoints returned down
- Model path: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf; provider: custom:llamacpp; Python 3.11.15
- API keys present for OpenRouter, OpenAI, Google Gemini, xAI; DeepSeek, NVIDIA NIM, Z.AI not set (values masked)

## Concepts
- SSH remote diagnostics
- Process and port monitoring
- Hermes agent / MCP watchdog
- Health check endpoints
- LLM inference (llamacpp, GGUF)

## Files
- `/home/davec/.hermes/hermes-agent/hermes`
- `/home/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`
- `/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`

_Importance: 5 · Confidence: 1_
