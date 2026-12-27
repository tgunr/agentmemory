---
type: CommandRun
title: Local LLM inference via qwen3:1.7b
description: curl POST to localhost:11434/v1/chat/completions
resource: agentmemory://observation/obs_mxuejryh_e51fbf779670
tags: ["local LLM inference", "Ollama API", "reasoning_effort none", "completion tokens", "commandrun"]
timestamp: 2026-12-19T12:37:29.801550+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

The agent executed a Python-prepared curl request to a local LLM endpoint running qwen3:1.7b with reasoning disabled. The inference took approximately 5.5 minutes and returned 429 completion tokens, with the response starting with a <think> block. The command was auto-approved despite being flagged for inline script execution.

## Facts
- Prepared request JSON with model=qwen3:1.7b, max_tokens=1024, reasoning_effort=none and sent via curl POST to http://localhost:11434/v1/chat/completions
- Command completed in 5m15.408s real time with exit code 0 and no error
- Response contained 429 completion tokens and content beginning with <think>
- Command was flagged for inline script execution via -c flag and auto-approved by saved 'always' approval
- Input/output temp files: /tmp/am_req.json, /tmp/am_req_17b_nothink.json, /tmp/am_resp_17b.json

## Concepts
- local LLM inference
- Ollama API
- reasoning_effort none
- completion tokens

## Files
- `/tmp/am_req.json`
- `/tmp/am_req_17b_nothink.json`
- `/tmp/am_resp_17b.json`

_Importance: 5 · Confidence: 1_
