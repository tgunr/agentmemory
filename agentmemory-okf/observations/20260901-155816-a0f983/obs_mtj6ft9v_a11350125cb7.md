---
type: CommandRun
title: AgentMemory API connectivity test via terminal
description: post_tool_call hook executed Python script to verify AM service reachability
resource: agentmemory://observation/obs_mtj6ft9v_a11350125cb7
tags: ["HTTP API health check", "Bearer token authentication", "AgentMemory service", "commandrun"]
timestamp: 2026-09-01T21:26:10.671759+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 4
confidence: 1
---
# Summary

A Python script was executed in a terminal hook to test connectivity to the local AgentMemory service. It loaded a secret from ~/.agentmemory/.env, made an authenticated search request, and confirmed the service is reachable with HTTP 200.

## Facts
- Python script read AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Sent POST request to http://127.0.0.1:3111/agentmemory/search with JSON body {"query":"consolidation test","limit":1}
- Used Bearer token authorization header loaded from env file
- Response: AM reachable: 200, exit code 0, no error

## Concepts
- HTTP API health check
- Bearer token authentication
- AgentMemory service

## Files
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
