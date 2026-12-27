---
type: CommandRun
title: 8B model inference request timed out against local server
description: curl to http://127.0.0.1:8000/v1/chat/completions returned HTTP 000 after 60s
resource: agentmemory://observation/obs_mupw6fus_f52ec2b2def5
tags: ["MLX model inference server debugging", "HTTP timeout and connection failure", "server error log analysis", "qwen3-8b-tq4 model", "commandrun"]
timestamp: 2026-10-01T18:53:02.784040+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A local inference server on port 8000 failed to respond to a simple "ping" chat completion request for the qwen3-8b-tq4 model, hitting the 60s curl timeout with no HTTP status and empty body. The investigation also checked disk prompt cache locations (only __pycache__ dirs found) and inspected server logs, revealing repeated "rms_norm" errors in the error log, indicating a likely model loading or inference crash.

## Facts
- POST request to /v1/chat/completions with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4, max_tokens=8, temperature=0
- Response: http=000 time=60.005927s; output file /tmp/p2.json was empty
- Found __pycache__ directories under /Users/davec/MCP_Local/turboquant-mlx (kernels, core, layers, integration, stream, models, root)
- grep found 4 occurrences of "rms_norm" in /Users/davec/Library/Logs/turboquant-serve.err
- Log files: turboquant-serve.err (280699 bytes, Oct 1) and turboquant-serve.log (54269 bytes, Aug 26)

## Concepts
- MLX model inference server debugging
- HTTP timeout and connection failure
- server error log analysis
- qwen3-8b-tq4 model

## Files
- `/tmp/p2.json`
- `/Users/davec/Library/Logs/turboquant-serve.err`
- `/Users/davec/Library/Logs/turboquant-serve.log`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
