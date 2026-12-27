---
type: CommandRun
title: Launched turboquant-mlx serve process on port 8000
description: Background server started for qwen3-8b-tq4 model
resource: agentmemory://observation/obs_mtblykqp_55de06a6a7cd
tags: ["turboquant", "mlx model serving", "qwen3", "background process", "commandrun"]
timestamp: 2026-08-27T14:18:30.909909+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

A turboquant-mlx serving process was launched in the background to host the qwen3-8b-tq4 model on 127.0.0.1:8000 with prompt concurrency 1 and a 4 GB Metal cache limit. Output is captured in /tmp/tq8-serve.log and the process is being watched for prompt processing progress events.

## Facts
- Background process started with pid 3897 and session_id proc_6e38cee3e22e
- Command: python -m turboquant_mlx.serve --model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 --host 127.0.0.1 --port 8000 --prompt-concurrency 1 --metal-cache-limit-gb 4
- Stdout/stderr redirected to /tmp/tq8-serve.log
- Watch pattern configured: "prompt processing progress"
- Exit code 0, no error reported at launch

## Concepts
- turboquant
- mlx model serving
- qwen3
- background process

## Files
- `/tmp/tq8-serve.log`

_Importance: 4 · Confidence: 1_
