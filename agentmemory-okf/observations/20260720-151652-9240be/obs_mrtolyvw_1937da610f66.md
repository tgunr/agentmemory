---
type: file_write
title: Wrote route_check.py to test LLM model routing
description: Created /tmp/route_check.py (resolved: /private/tmp/route_check.py)
resource: agentmemory://observation/obs_mrtolyvw_1937da610f66
tags: ["file write", "OpenRouter API integration", "LLM model routing check", "subprocess curl HTTP request", "environment variable loading from .env", "file_write"]
timestamp: 2026-07-20T20:33:08.056736+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Wrote a Python routing-check script to /tmp/route_check.py that loads an OpenAI API key from a local .env file and calls the kilo.ai OpenRouter-compatible chat completions endpoint with qwen3:latest, requesting a minimal completion. The write succeeded with lint passing, and the script prints the routed model name from the API response to verify which model is being served.

## Facts
- Tool: write_file; bytes written: 716; dirs created: true; lint status: ok
- Script reads OPENAI_API_KEY from /Users/davec/.agentmemory/.env
- Script POSTs to https://api.kilo.ai/api/openrouter/chat/completions using qwen3:latest
- Request asks model to reply with the word "pong" (max_tokens: 5)
- Response is parsed as JSON and the routed model is printed

## Concepts
- file write
- OpenRouter API integration
- LLM model routing check
- subprocess curl HTTP request
- environment variable loading from .env

## Files
- `/private/tmp/route_check.py`

_Importance: 5 · Confidence: 1_
