---
type: CommandRun
title: TurboQuant MLX server restart and generation test failed
description: Shell command attempted to restart inference on port 8000 and test chat completion
resource: agentmemory://observation/obs_mt9vlw8z_a2f662cabdcc
tags: ["LLM inference server", "TurboQuant MLX", "OpenAI-compatible chat API", "shell command escaping", "tq08.sh", "qwen3-8b-tq4", "commandrun"]
timestamp: 2026-08-26T09:13:03.104067+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A restart-and-test sequence for the TurboQuant MLX inference server was executed. Port 8008 was confirmed down, an existing serve process occupied port 8000, and the tq08.sh restart script was called followed by a chat completion curl test. However, the shell command failed with exit code 255 due to heavy quoting/escaping corruption in the command string, so the generation test did not complete and no model output was captured.

## Facts
- Port 8008 returned HTTP 000 (connection refused, service down)
- Existing turboquant_mlx.serve process found on port 8000 (PID 60261, model qwen3-8b-tq4)
- Script tq08.sh invoked with stop then start to restart port 8000 fresh
- Full generation test targeted /v1/chat/completions with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Test prompt was "Reply with just the word pong." with max_tokens 200, temperature 0
- Command exited with code 255, indicating shell execution failure likely from quoting/escaping issues
- Output was saved to /tmp/tq08_full.json but no test result visible due to early failure

## Concepts
- LLM inference server
- TurboQuant MLX
- OpenAI-compatible chat API
- shell command escaping
- tq08.sh
- qwen3-8b-tq4

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/tmp/tq08_full.json`

_Importance: 5 · Confidence: 1_
