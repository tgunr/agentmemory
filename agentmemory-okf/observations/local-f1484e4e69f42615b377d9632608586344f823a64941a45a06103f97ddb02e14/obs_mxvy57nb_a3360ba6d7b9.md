---
type: CommandRun
title: Verified AgentMemory API sessions via localhost
description: post_tool_call observation executing Python via terminal
resource: agentmemory://observation/obs_mxvy57nb_a3360ba6d7b9
tags: ["AgentMemory API", "localhost HTTP API", "Bearer token authentication", "session count verification", "commandrun"]
timestamp: 2026-12-20T14:33:48.791736+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

The post_tool_call hook ran a Python script that authenticated to the local AgentMemory API on port 3111 using a Bearer token from ~/.agentmemory/.env, confirming 10,722 active sessions. The observer debug log corroborates a successful observation submission (HTTP 201) and successful plugin registration, indicating the agent memory pipeline is operational.

## Facts
- Executed Python code via terminal that read AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Called http://127.0.0.1:3111/agentmemory/sessions with Bearer auth and received 10722 sessions
- Debug log at ~/.hermes/agentmemory_observer_debug.log shows observation success: 201
- Debug log shows Plugin registered successfully!
- Command completed with exit code 0 in 3.58 seconds, 3 tool calls made

## Concepts
- AgentMemory API
- localhost HTTP API
- Bearer token authentication
- session count verification

## Files
- `~/.agentmemory/.env`
- `~/.hermes/agentmemory_observer_debug.log`

_Importance: 5 · Confidence: 1_
