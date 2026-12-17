---
type: CommandRun
title: Inspect turboquant-serve logs
description: Tailing service logs for debugging
resource: agentmemory://observation/obs_mtbepa7e_f92c24cc10d5
tags: ["server logs", "API endpoints", "PolarQuantized", "LLM inference", "HTTP 404/500 errors", "commandrun"]
timestamp: 2026-08-27T10:55:20.026322+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 4
confidence: 1
---
# Summary

The user inspected the logs for the turboquant-serve service to diagnose issues. The logs reveal a transition from 500 errors and various 404s to successful 200 OK responses for chat completions, alongside information about layer quantization.

## Facts
- Service logs show several 404 Not Found errors for endpoints like /v1/props, /props, /version, and /api/show
- Initial /v1/chat/completions requests resulted in 500 Internal Server Error
- Subsequent /v1/chat/completions requests returned 200 OK
- Log indicates "PolarQuantized versions" being used for model layers
- Prompt processing progress is visible in the error logs (e.g., 32234/69602)

## Concepts
- server logs
- API endpoints
- PolarQuantized
- LLM inference
- HTTP 404/500 errors

## Files
- `~/Library/Logs/turboquant-serve.log`
- `~/Library/Logs/turboquant-serve.err`

_Importance: 4 · Confidence: 1_
