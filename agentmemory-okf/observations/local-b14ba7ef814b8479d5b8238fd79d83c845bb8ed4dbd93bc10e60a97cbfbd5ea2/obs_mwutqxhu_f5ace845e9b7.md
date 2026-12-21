---
type: CommandRun
title: AgentMemory viewer sessions endpoint returned HTTP 404
description: Diagnostic curl probe against local AgentMemory viewer API
resource: agentmemory://observation/obs_mwutqxhu_f5ace845e9b7
tags: ["AgentMemory viewer API", "HTTP 404", "curl localhost probing", "Bearer token authentication", "commandrun"]
timestamp: 2026-11-24T15:03:15.474334+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 2
confidence: 1
---
# Summary

A terminal command probed the local AgentMemory viewer sessions endpoint using a Bearer secret from ~/.agentmemory/.env. It received HTTP 404 with curl exit code 0, suggesting the route or path may be incorrect or not exposed rather than a connection failure; verify the endpoint configuration.

## Facts
- Ran a curl GET request to http://localhost:3111/agentmemory/viewer/sessions
- Used Authorization: Bearer token loaded from ~/.agentmemory/.env as AGENTMEMORY_SECRET; token value not exposed
- Response output was HTTP 404 with curl exit_code 0
- Tool status was ok and is_error was false despite the HTTP 404

## Concepts
- AgentMemory viewer API
- HTTP 404
- curl localhost probing
- Bearer token authentication

## Files
- `~/.agentmemory/.env`

_Importance: 2 · Confidence: 1_
