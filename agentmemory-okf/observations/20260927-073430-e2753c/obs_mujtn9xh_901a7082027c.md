---
type: CommandRun
title: API tool count limit causes 400 errors on chat completions
description: Probed localhost:8001/v1/chat/completions with modified request bodies
resource: agentmemory://observation/obs_mujtn9xh_901a7082027c
tags: ["HTTP API testing", "LLM chat completions", "tool calling / function calling", "invalid_request_error", "commandrun"]
timestamp: 2026-09-27T12:55:32.355267+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

A Python script probed a local chat completions API to identify failure conditions. Results show the endpoint rejects requests with excessive tool definitions (100 tools fail, 50 succeed) and also rejects a truncated system message, suggesting both a tool count ceiling and system message validation rules.

## Facts
- Full request from /tmp/kilo-req-dump.json returned 400 invalid_request_error
- Removing tools and tool_choice returned OK
- 100 tools returned 400, while 50 and 10 tools returned OK
- Truncating system message to 1000 chars returned 400 with message starting "Invalid"
- Script exited with code 0 and no Python errors

## Concepts
- HTTP API testing
- LLM chat completions
- tool calling / function calling
- invalid_request_error

## Files
- `/tmp/kilo-req-dump.json`

_Importance: 5 · Confidence: 1_
