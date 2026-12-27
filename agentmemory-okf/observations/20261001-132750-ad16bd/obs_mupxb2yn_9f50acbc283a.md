---
type: CommandRun
title: Verified TurboQuant MLX server health and Hermes profile config
description: Post-tool diagnostic confirmed local API responds and no develop profile references remain
resource: agentmemory://observation/obs_mupxb2yn_9f50acbc283a
tags: ["TurboQuant MLX server", "launchctl service status", "local OpenAI-compatible chat completions API", "Hermes profile configuration", "process RSS monitoring", "commandrun"]
timestamp: 2026-10-01T19:24:38.973053+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

A post-tool diagnostic checked the TurboQuant MLX service and local API after prior changes. The launchctl and ps checks found the service process, and the chat completion request returned HTTP 200, though reported RSS was only 0.02 GB. The Hermes profile search found no profiles/develop references, with the expected profile directories present.

## Facts
- Diagnostic command completed with exit code 0
- launchctl list contains com.turboquant.serve with PID 86528 and reported status -15
- ps found a turboquant_mlx.serve process with PID 86528 and RSS 0.02 GB
- POST to http://127.0.0.1:8000/v1/chat/completions returned HTTP 200 using model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 with a ping prompt, max_tokens 5, and temperature 0; response saved to /tmp/f.json
- grep for profiles/develop in ~/.hermes/config.yaml and ~/.hermes/profiles/*/config.yaml produced no matches
- ~/.hermes/profiles contains ai, cc, default, designer, ollama, personal, ranch, shop, and systems

## Concepts
- TurboQuant MLX server
- launchctl service status
- local OpenAI-compatible chat completions API
- Hermes profile configuration
- process RSS monitoring

## Files
- `/tmp/f.json`

_Importance: 2 · Confidence: 1_
