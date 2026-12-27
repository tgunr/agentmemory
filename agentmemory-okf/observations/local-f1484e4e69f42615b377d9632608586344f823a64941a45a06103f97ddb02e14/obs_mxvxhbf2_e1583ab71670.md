---
type: CommandRun
title: Queried AgentMemory sessions and inspected agent.log for MCP errors
description: post_tool_call hook via execute_code; user=davec, profile=develop
resource: agentmemory://observation/obs_mxvxhbf2_e1583ab71670
tags: ["AgentMemory sessions", "MCP server connection", "agentmemory", "Hermes memory system", "commandrun"]
timestamp: 2026-12-20T14:15:13.933364+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed Python code that queried the local AgentMemory API for sessions started after 13:50 and tailing agent.log for agentmemory entries. The session list confirms 6 active recent sessions, mostly under /Users/davec/.hermes. The log reveals a history of MCP connection failures for agentmemory due to a missing standalone.mjs executable, followed by successful registration and activation as the memory provider. This matters for diagnosing memory system availability and session tracking in the Hermes environment.

## Facts
- Code fetched sessions from http://127.0.0.1:3111/agentmemory/sessions using AGENTMEMORY_SECRET from ~/.agentmemory/.env
- 6 recent sessions found since 2026-12-20T13:50; IDs include local-5dc4aa84aed0b7c8..., local-ec0135cb89ec74c7..., hermes-6159cf81c8631e99..., local-f1484e4e69f42615...
- Most sessions are active; project is /Users/davec/.hermes or 'Work'; agentId mostly None except hermes-0589b57bf3873149cc96060bcaad4e55
- agent.log shows MCP server 'agentmemory' initially failed with FileNotFoundError for /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- agentmemory was later registered (3 tools) and activated at 2026-12-20 08:09
- Session local-f1484e4e69f42615... started at 2026-12-20T14:15:06.005Z with observationCount 1

## Concepts
- AgentMemory sessions
- MCP server connection
- agentmemory
- Hermes memory system

## Files
- `~/.agentmemory/.env`
- `~/.hermes/profiles/develop/logs/agent.log`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`

_Importance: 5 · Confidence: 1_
