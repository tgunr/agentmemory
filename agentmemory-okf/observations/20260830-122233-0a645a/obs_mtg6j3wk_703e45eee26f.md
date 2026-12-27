---
type: CommandRun
title: SSH health check to pve.local LLM API failed with http=000
description: curl to localhost:8080 returned no response; /tmp/reply.json missing
resource: agentmemory://observation/obs_mtg6j3wk_703e45eee26f
tags: ["SSH remote command execution", "Local LLM API health check", "GGUF model inference", "HTTP status 000 connection failure", "commandrun"]
timestamp: 2026-08-30T19:05:25.886943+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH command to pve.local attempted to query a locally running LLM API on port 8080 using a Qwen2.5-14B GGUF model, expecting the exact string "LOCAL_LLM_ACTIVE". The curl request returned http=000, indicating no HTTP response was received, so /tmp/reply.json was never created and the downstream python3 JSON parser failed with FileNotFoundError. The overall command still exited with code 0.

## Facts
- SSH target: pve.local
- Target endpoint: http://127.0.0.1:8080/v1/chat/completions
- Model: /home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf (Qwen2.5-14B Instruct GGUF)
- Expected reply: exactly "LOCAL_LLM_ACTIVE"
- Actual HTTP code: 000 (no response)
- /tmp/reply.json was not created; python3 raised FileNotFoundError
- Command exit code: 0 despite inner script failure

## Concepts
- SSH remote command execution
- Local LLM API health check
- GGUF model inference
- HTTP status 000 connection failure

## Files
- `/tmp/reply.json`
- `/home/davec/models/qwen2.5-14b-instruct-q4_k_m-00001-of-00003.gguf`

_Importance: 4 · Confidence: 1_
