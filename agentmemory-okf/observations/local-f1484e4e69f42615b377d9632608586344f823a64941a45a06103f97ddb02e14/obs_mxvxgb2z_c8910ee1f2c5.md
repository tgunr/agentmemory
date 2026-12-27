---
type: CommandRun
title: Inspected Agent Memory sessions via local API
description: Counted live local Agent Memory sessions using terminal tool and authenticated API request
resource: agentmemory://observation/obs_mxvxgb2z_c8910ee1f2c5
tags: ["Agent Memory API", "system hooks", "post_tool_call", "local API inspection", "commandrun"]
timestamp: 2026-12-20T14:14:26.843018+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

The agent ran a Python snippet using the terminal tool to query the local Agent Memory API and count active sessions. It extracted the API secret from ~/.agentmemory/.env, made an authenticated request to the sessions endpoint, and parsed the JSON response. The system reported 10,679 sessions with sample data showing a completed session in the hermes-agent project.

## Facts
- Executed Python code via hermes_tools.terminal to query http://127.0.0.1:3111/agentmemory/sessions
- Authenticated using AGENTMEMORY_SECRET extracted from ~/.agentmemory/.env via Bearer token
- API returned 10679 sessions
- Sample session id cb731076e754, project /Users/davec/.hermes/hermes-agent, status completed, observationCount 4
- Sample session concepts: system hooks, post_tool_call, missing telemetry
- Command completed with exit_code 0, duration 1.22 seconds, 1 tool call made

## Concepts
- Agent Memory API
- system hooks
- post_tool_call
- local API inspection

## Files
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
