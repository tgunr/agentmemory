---
type: FileRead
title: TurboQuant MLX provider reference lines 30-85
description: Smoke tests, logs, Hermes provider config, and model-switch quick commands
resource: agentmemory://observation/obs_mt927chu_3fa866d93a47
tags: ["TurboQuant MLX", "local model serving", "Hermes provider config", "smoke test", "quick commands", "fileread"]
timestamp: 2026-08-25T19:29:55.455934+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 4
confidence: 1
---
# Summary

This reference excerpt documents how to validate a TurboQuant MLX serve, where to inspect its logs, how to configure Hermes to use it, and how to define per-profile slash commands for switching between 14B and 27B models. The key operational takeaway is to trust completions smoke tests over health checks and to use absolute model paths with the turboquant provider key.

## Facts
- Health check curl http://localhost:8080/health can be misleading.
- Completions smoke test posts to http://localhost:8080/v1/chat/completions with model qwen3-14b-tq4, one user message "Say hi in 3 words", max_tokens 10, temperature 0, and --max-time 30.
- If health is OK but completions are empty or time out, the serve process is likely stalled mid-generation; inspect logs for the last "Prompt processing progress" entry.
- 14B log path is ~/Library/Logs/turboquant-14b-serve.log and 27B log path is ~/Library/Logs/turboquant-serve.log.
- A stale last log timestamp means the process is alive but stuck on a request.
- Hermes provider key is turboquant, with api http://127.0.0.1:8080/v1 or :8083 for 27B, api_key not-needed, and default_model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4.
- Model IDs must be absolute filesystem paths; the 14B model has context_length 131072.
- Quick commands are defined per profile in profiles/<name>/config.yaml under quick_commands and are not inherited globally.
- tq14 runs tq_switch.sh 14, tq27 runs tq_switch.sh 27, and reset runs hermes session reset.
- Switching from 27B to 14B unloads the 27B serve first to free RAM before starting the 14B serve.

## Concepts
- TurboQuant MLX
- local model serving
- Hermes provider config
- smoke test
- quick commands

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/references/turboquant-mlx.md`

_Importance: 4 · Confidence: 1_
