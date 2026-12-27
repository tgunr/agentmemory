---
type: CommandRun
title: Skill creation rejected: description exceeds 60-char limit
description: skill_manage action=create category=mlops for TurboQuant-MLX serving under Hermes
resource: agentmemory://observation/obs_mt9w6f12_98b70ca786dc
tags: ["TurboQuant-MLX serving", "Hermes model wiring", "TQ4 quantized model conversion", "skill description length constraint", "commandrun"]
timestamp: 2026-08-26T09:29:00.562836+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Attempted to create an MLOps skill for TurboQuant-MLX model serving under Hermes, but the tool rejected it because the description field was 320 characters, far exceeding the 60-character budget. The system requires a one-sentence trigger-first description ending in a period, with all detail placed in the skill body. This is a constraint discovery for future skill registrations.

## Facts
- Skill creation failed: description was 320 chars, violating the 60-char system-prompt budget
- Required description format: one sentence, trigger first, ends with a period, max 60 chars
- Skill index truncates longer descriptions to 57 chars + '...', destroying routing signal
- Detail must be moved into the skill body instead of the description
- Skill targets TurboQuant-MLX quantized model serving under Hermes (default/develop/ollama profiles)
- Workflow: convert base model (e.g. Qwen/Qwen3-8B) to TQ4 via turboquant_mlx.convert, serve via turboquant_mlx.serve, wire turboquantNN provider + /tqNN quick_command
- Conversion flags mirrored from /tq14: --bits 4 --group-size 64 --streaming
- Serve flags: --prompt-concurrency 1 --metal-cache-limit-gb 4, port 8000, host 127.0.0.1
- Work directory: /Users/davec/MCP_Local/turboquant-mlx-work/
- Python venv: /Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python
- Serve log: /Users/davec/Library/Logs/turboquant-8b-serve.log

## Concepts
- TurboQuant-MLX serving
- Hermes model wiring
- TQ4 quantized model conversion
- skill description length constraint

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/`
- `/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python`
- `/Users/davec/Library/Logs/turboquant-8b-serve.log`

_Importance: 5 · Confidence: 1_
