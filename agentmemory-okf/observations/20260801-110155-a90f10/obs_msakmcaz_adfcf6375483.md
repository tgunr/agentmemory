---
type: CommandRun
title: llama.cpp completion test reveals server not running
description: Terminal curl to localhost:8080 failed; error log shows port bind failure
resource: agentmemory://observation/obs_msakmcaz_adfcf6375483
tags: ["llama.cpp server", "HTTP API testing", "port binding error", "model not found", "commandrun"]
timestamp: 2026-08-01T16:13:31.970765+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

A completion test was run against the local llama.cpp server to verify model llama3.2:3b. The server returned a 400 model-not-found error, and the error log reveals the root cause: llama_server failed to bind to port 8080 and exited, so no model was loaded and the endpoint was not actually serving.

## Facts
- Command tested llama.cpp chat completions endpoint at http://127.0.0.1:8080/v1/chat/completions with model llama3.2:3b
- API returned HTTP 400: model 'llama3.2:3b' not found
- /tmp/llamacpp.err.log shows llama_server could not bind HTTP server socket to 127.0.0.1:8080 and exited
- Security scan flagged MEDIUM schemeless URL and HIGH pipe-to-interpreter (curl | python3), auto-approved

## Concepts
- llama.cpp server
- HTTP API testing
- port binding error
- model not found

## Files
- `/tmp/llamacpp.err.log`

_Importance: 5 · Confidence: 1_
