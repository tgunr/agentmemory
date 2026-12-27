---
type: Error
title: FastAPI middleware stack TypeError caused process kill
description: POST /v1/chat/completions returned 500 before session proc_c4881cdd0c0a was terminated
resource: agentmemory://observation/obs_mtg61jn4_4bedfd5b949b
tags: ["FastAPI middleware stack", "ASGI application startup error", "TypeError middleware unpacking", "error"]
timestamp: 2026-08-30T18:51:46.476848+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A process session was killed after its FastAPI ASGI application failed during middleware stack construction. The build_middleware_stack function encountered a non-iterable type object in the middleware list where it expected (cls, args, kwargs) tuples, causing a TypeError and 500 response on POST /v1/chat/completions before termination.

## Facts
- Process action: kill, session_id: proc_c4881cdd0c0a, termination_source: process.kill
- Error: TypeError: cannot unpack non-iterable type object in FastAPI build_middleware_stack
- Location: fastapi/applications.py line 1065, iterating reversed(middleware) with for cls, args, kwargs
- A middleware entry was a bare type object instead of an iterable (cls, args, kwargs) tuple
- Request POST /v1/chat/completions HTTP/1.1 from 127.0.0.1:42244 returned 500 Internal Server Error
- Environment: Python 3.11 venv at /home/davec/.hermes/hermes-agent/venv

## Concepts
- FastAPI middleware stack
- ASGI application startup error
- TypeError middleware unpacking

## Files
- `/home/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages/fastapi/applications.py`

_Importance: 5 · Confidence: 1_
