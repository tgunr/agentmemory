---
type: CommandRun
title: Local MLX model server requests both timed out
description: Testing OpenAI-compatible chat completions endpoint at 127.0.0.1:8000
resource: agentmemory://observation/obs_mupw45qe_d0c4f511f2ef
tags: ["MLX model serving", "OpenAI-compatible API", "localhost server connectivity", "curl request timeout", "commandrun"]
timestamp: 2026-10-01T18:51:16.353795+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

Two curl POST requests to a local MLX model serving endpoint both hit their timeout limits (90s and 180s) with http=000 responses, indicating the server at 127.0.0.1:8000 is down or unreachable. Since no response bodies were written, the subsequent python JSON parsing failed with FileNotFoundError for both /tmp/tq27.json and /tmp/tqlong.json.

## Facts
- First curl request to http://127.0.0.1:8000/v1/chat/completions with model /Users/davec/MCP_Local/turboquant-mlx/Qwen3.8-27B-tq4-g64 timed out after 90s, returned http=000
- Second curl request with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 timed out after 180s, returned http=000
- Output JSON files /tmp/tq27.json and /tmp/tqlong.json were not created, causing FileNotFoundError in downstream python parsing
- The local server at 127.0.0.1:8000 is not responding to requests

## Concepts
- MLX model serving
- OpenAI-compatible API
- localhost server connectivity
- curl request timeout

## Files
- `/tmp/tq27.json`
- `/tmp/tqlong.json`

_Importance: 5 · Confidence: 1_
