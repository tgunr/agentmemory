---
type: discovery
title: Retrieved agentmemory session list
description: MCP memory_sessions call with limit 5 returned five active sessions
resource: agentmemory://observation/obs_my09fxvd_daa2fb38da63
tags: ["agentmemory", "memory_sessions", "MCP tool", "session retrieval", "discovery"]
timestamp: 2026-12-23T15:01:09.817877+00:00
source: agentmemory
session_id: local-5e7d3a44f947491c70cbe2199e7ea0924ae8ea7420ff91ed58a316da50d2c614
importance: 2
confidence: 1
---
# Summary

The agent queried the agentmemory MCP memory_sessions tool with a limit of 5 and received five active sessions across /home/davec/.hermes and /Users/davec/.hermes. Observation counts range from 5 to 16, with the most recent session under /home/davec/.hermes having 10 observations. This supplies current memory-session context for the cron/task execution.

## Facts
- Tool mcp__agentmemory__memory_sessions completed successfully with status ok and no error for task cron:d83aeb5238b5:55fb095cc2e649aab0772fc4a3dd6068.
- The response included a nextCursor for pagination but no cursor value was needed here.
- Session local-5e7d3a44f947491c70cbe2199e7ea0924ae8ea7420ff91ed58a316da50d2c614 has cwd /home/davec/.hermes, 10 observations, started 2026-12-23T15:00:43.769Z, updated 2026-12-23T15:01:09.491Z, and is active.
- Session local-a8f89beb762fc93265eed5359e49c8836c77f8f0f7cf23ef61b26a28a212f077 has cwd /Users/davec/.hermes, 16 observations, started 2026-12-23T15:00:10.238Z, updated 2026-12-23T15:01:05.178Z, and is active.
- Session local-549ca28d5045121bb80faeae12578b03fde8ad0851646b5f594e5ddf42691f95 has cwd /Users/davec/.hermes, 5 observations, started 2026-12-23T15:00:09.483Z, updated 2026-12-23T15:00:14.304Z, and is active.
- Session local-4cd9e6d9765ecc8661b87e0ffd5ddaaf4eb22e00bf435d043673e7ca76a007ae has cwd /Users/davec/.hermes, 13 observations, started 2026-12-23T14:30:11.228Z, updated 2026-12-23T14:31:37.123Z, and is active.
- Session local-575af686f56830dabcb3ccb6bd0d47ff8eb3ba813bfc96bd7e312f678eae890f has cwd /home/davec/.hermes, 6 observations, started 2026-12-23T14:00:42.923Z, updated 2026-12-23T14:00:52.728Z, and is active.

## Concepts
- agentmemory
- memory_sessions
- MCP tool
- session retrieval

_Importance: 2 · Confidence: 1_
