---
type: CommandRun
title: Killed llama.cpp server process session
description: post_tool_call hook for process.kill on session proc_a547eb9f0991
resource: agentmemory://observation/obs_mtg5v2kp_344514e05a1f
tags: ["llama.cpp server", "FastAPI request validation", "response_format json_schema incompatibility", "process termination", "commandrun"]
timestamp: 2026-08-30T18:46:44.421473+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A managed process running a llama.cpp completion server was terminated with process.kill. Prior to termination, the server was failing chat completion requests because the caller specified response_format.type as 'json_schema', which is not supported by this llama_cpp server build—only 'text' or 'json_object' are valid. This indicates an LLM integration mismatch that needs the response format adjusted before restarting the server.

## Facts
- Process session proc_a547eb9f0991 was killed via action kill; termination_source is process.kill
- The process hosted a llama_cpp server (FastAPI) exposing POST /v1/chat/completions
- Server returned 500 Internal Server Error due to RequestValidationError on response_format.type
- llama_cpp server only accepts 'text' or 'json_object' for response_format.type; request sent 'json_schema'
- Error traced to llama_cpp/server/app.py line 376 and fastapi/routing.py line 489

## Concepts
- llama.cpp server
- FastAPI request validation
- response_format json_schema incompatibility
- process termination

## Files
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/llama_cpp/server/app.py`
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/fastapi/routing.py`

_Importance: 5 · Confidence: 1_
