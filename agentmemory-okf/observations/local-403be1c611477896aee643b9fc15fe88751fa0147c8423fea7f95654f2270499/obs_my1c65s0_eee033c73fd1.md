---
type: CommandRun
title: Port 3111 listener check and agentmemory process enumeration
description: Diagnostic terminal command checking port 3111 and agentmemory processes
resource: agentmemory://observation/obs_my1c65s0_eee033c73fd1
tags: ["port listener check", "process enumeration", "agentmemory MCP server", "commandrun"]
timestamp: 2026-12-24T09:05:18.528461+00:00
source: agentmemory
session_id: local-403be1c611477896aee643b9fc15fe88751fa0147c8423fea7f95654f2270499
importance: 3
confidence: 1
---
# Summary

A terminal command checked whether port 3111 was listening and listed all agentmemory-related processes. The output shows ssh listening on 127.0.0.1:3111 and numerous agentmemory MCP and standalone processes running from Homebrew and /Volumes/AI paths, indicating multiple agentmemory instances are active.

## Facts
- Port 3111 is LISTENing on 127.0.0.1 via ssh process PID 12326 owned by user davec
- Multiple node processes running /opt/homebrew/bin/agentmemory-mcp
- Multiple node processes running /Volumes/AI/agentmemory/dist/standalone.mjs
- Multiple npm exec @agentmemory/mcp processes running
- Command succeeded with exit code 0 and 515ms duration

## Concepts
- port listener check
- process enumeration
- agentmemory MCP server

## Files
- `/opt/homebrew/bin/agentmemory-mcp`
- `/Volumes/AI/agentmemory/dist/standalone.mjs`

_Importance: 3 · Confidence: 1_
