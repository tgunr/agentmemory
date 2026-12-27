---
type: CommandRun
title: curl to local LLM API failed with KeyError: content
description: Terminal command piped curl response to python3 JSON parser
resource: agentmemory://observation/obs_mt9vklsz_acced2f532d9
tags: ["LLM API chat completions", "MLX model serving", "pipe to interpreter security", "KeyError JSON parsing", "commandrun"]
timestamp: 2026-08-26T09:12:02.912187+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A curl request to a locally served Qwen3-8B MLX model API returned a response that lacked the expected message.content field, causing the downstream python3 JSON parser to raise KeyError: 'content'. The command was flagged by a security scan for piping curl output directly into an interpreter but was auto-approved. This indicates the LLM API response structure did not match the OpenAI chat completions schema expected by the client code.

## Facts
- Command: curl -s http://127.0.0.1:8000/v1/chat/completions with model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4
- Request asked model to reply with just the word "pong", max_tokens 15, temperature 0
- Python parser failed with KeyError: 'content' on r['choices'][0]['message']['content']
- Exit code was 0 despite the traceback; error field was null
- Security scan flagged as HIGH: pipe curl output directly to python3 interpreter
- Command was auto-approved by smart approval after security flag

## Concepts
- LLM API chat completions
- MLX model serving
- pipe to interpreter security
- KeyError JSON parsing

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`

_Importance: 5 · Confidence: 1_
