---
type: CommandRun
title: Verified llama.cpp server responding and launchctl service healthy
description: POST /v1/chat/completions on 127.0.0.1:8081 returned expected text
resource: agentmemory://observation/obs_msakphpw_4d1e1a47de7d
tags: ["llama.cpp local inference", "launchctl service management", "OpenAI-compatible chat completions API", "commandrun"]
timestamp: 2026-08-01T16:15:58.959509+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 5
confidence: 1
---
# Summary

A curl smoke test confirmed the locally managed llama.cpp server is serving chat completions correctly and returning the exact requested string. The launchctl entry confirms the service is loaded and running under the com.davec.llamacpp label.

## Facts
- Endpoint http://127.0.0.1:8081/v1/chat/completions responded with finish_reason stop and content "llama.cpp works"
- Model used: llama3.2:3b (system_fingerprint b10050-b15ca938a)
- Token usage: 5 completion, 42 prompt, 47 total; prompt throughput ~277 tokens/s
- launchctl shows com.davec.llamacpp running with PID 14368 and last exit status 0

## Concepts
- llama.cpp local inference
- launchctl service management
- OpenAI-compatible chat completions API

_Importance: 5 · Confidence: 1_
