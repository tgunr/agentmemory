---
type: file_write
title: Wrote route_raw.py API test script
description: Python script reads API key and calls Kilo AI OpenRouter endpoint
resource: agentmemory://observation/obs_mrtom68f_6fdea0dda722
tags: ["subprocess curl API call", "API key from env file", "OpenRouter-compatible chat completions", "Bearer token authentication", "file_write"]
timestamp: 2026-07-20T20:33:17.580807+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

A Python script was created at /tmp/route_raw.py that reads an API key from a local environment file and submits a chat completion request to the Kilo AI OpenRouter proxy via curl subprocess. The script targets model qwen3:latest with a minimal prompt and prints the raw response. The file was written successfully with lint passing.

## Facts
- Wrote 524-byte Python script to /tmp/route_raw.py (resolved: /private/tmp/route_raw.py)
- Script extracts OPENAI_API_KEY from /Users/davec/.agentmemory/.env using regex
- Sends POST to https://api.kilo.ai/api/openrouter/chat/completions with Bearer authorization
- Uses model qwen3:latest, max_tokens 5, message "reply with the word: pong"
- Lint status ok; no errors reported

## Concepts
- subprocess curl API call
- API key from env file
- OpenRouter-compatible chat completions
- Bearer token authentication

## Files
- `/private/tmp/route_raw.py`

_Importance: 5 · Confidence: 1_
