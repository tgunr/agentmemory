---
type: CommandRun
title: MCP session skill/assistant activation and tool availability check
description: Local MCP server at 127.0.0.1:64832 via python3 stdlib client
resource: agentmemory://observation/obs_mwcmr6hk_2989737aca1d
tags: ["MCP protocol", "BTT skills and assistant activation", "tool availability and session state", "commandrun"]
timestamp: 2026-11-11T21:27:38.644251+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

An MCP client session was established to a local server, the btt-config skill and Kilo assistant were activated, but run_javascript remained unavailable even after activation. The session requires activating the correct skill/assistant combination and refreshing tools/list before the tool becomes callable.

## Facts
- MCP initialize completed with protocolVersion 2025-06-18, clientInfo name=hermes version=1.0
- Skill btt-config activated successfully; activeSkillIds=['btt-config']
- Assistant Kilo activated; refreshTools=True
- tools/list returned 8 tools; run_javascript is NOT among them
- Calling run_javascript with code "return JSON.stringify(Object.keys(ai))" returned isError=true with message: Tool is unavailable in this session. Activate the appropriate skill or assistant and refresh tools/list.

## Concepts
- MCP protocol
- BTT skills and assistant activation
- tool availability and session state

## Files
- `/tmp`

_Importance: 5 · Confidence: 1_
