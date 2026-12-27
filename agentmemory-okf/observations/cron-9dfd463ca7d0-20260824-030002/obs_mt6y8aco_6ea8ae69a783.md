---
type: CommandRun
title: Desktop commander lists blocked session PID 2642
description: mcp__desktop_commander__list_sessions returned process details
resource: agentmemory://observation/obs_mt6y8aco_6ea8ae69a783
tags: ["desktop process monitoring", "blocked process", "MCP desktop commander", "commandrun"]
timestamp: 2026-08-24T08:03:08.517899+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260824_030002
importance: 4
confidence: 1
---
# Summary

The desktop commander session listing tool returned a single active process with PID 2642 that is currently blocked and has been running for 129 seconds. The observation occurred via a post_tool_call hook at 2026-08-24T08:03:08.517899+00:00. This indicates a potentially stuck desktop process that may require investigation.

## Facts
- Tool: mcp__desktop_commander__list_sessions
- PID: 2642
- Blocked: true
- Runtime: 129 seconds
- Input: empty object

## Concepts
- desktop process monitoring
- blocked process
- MCP desktop commander

_Importance: 4 · Confidence: 1_
