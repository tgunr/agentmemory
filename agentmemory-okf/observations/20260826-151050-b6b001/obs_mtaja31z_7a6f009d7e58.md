---
type: CommandRun
title: Probed agentmemory HTTP endpoints on localhost:3111
description: Used Bearer token to query sessions, memories, projects, stats
resource: agentmemory://observation/obs_mtaja31z_7a6f009d7e58
tags: ["agentmemory API", "HTTP endpoint probing", "Bearer token authentication", "システムフック", "commandrun"]
timestamp: 2026-08-26T20:15:42.836807+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 5
confidence: 1
---
# Summary

A terminal command probed four agentmemory API endpoints on localhost:3111 using a Bearer token. Sessions and memories endpoints returned JSON data; projects and stats returned empty. The session data revealed concepts related to system hooks and missing telemetry, while a memory referenced UV printing and white oak surface preparation.

## Facts
- Command iterated endpoints: /agentmemory/sessions, /agentmemory/memories, /agentmemory/projects, /agentmemory/stats
- /agentmemory/sessions returned session data including session id cb731076e754 at /Users/davec/.hermes/hermes-agent with concepts "system hooks", "post_tool_call", "missing telemetry"
- /agentmemory/memories returned a memory titled "Love State test memory - white oak UV printing" about UV printing surface preparation
- /agentmemory/projects returned empty response
- /agentmemory/stats returned no visible content

## Concepts
- agentmemory API
- HTTP endpoint probing
- Bearer token authentication
- システムフック

## Files
- `localhost:3111/agentmemory/sessions`
- `localhost:3111/agentmemory/memories`
- `localhost:3111/agentmemory/projects`
- `localhost:3111/agentmemory/stats`

_Importance: 5 · Confidence: 1_
