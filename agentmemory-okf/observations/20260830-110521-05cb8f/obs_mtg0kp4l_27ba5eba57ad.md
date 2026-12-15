---
type: FileRead
title: Read API Triggers Implementation
description: Inspecting /src/triggers/api.ts for API endpoint definitions
resource: agentmemory://observation/obs_mtg0kp4l_27ba5eba57ad
tags: ["API Triggers", "HTTP Middleware", "Agent Isolation", "Input Validation", "TypeScript", "fileread"]
timestamp: 2026-08-30T16:18:42.354370+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 4
confidence: 1
---
# Summary

The user is examining the API trigger implementation to understand how different functional calls are exposed via HTTP. This includes validation logic for search parameters and the mechanism for propagating agent isolation IDs.

## Facts
- The file contains HTTP trigger registrations using an `sdk.registerTrigger` pattern.
- Endpoint `/agentmemory/search` (POST) handles queries with support for `token_budget` validation and `agentId` propagation (per issue #817).
- Endpoint `/agentmemory/compress-file` (POST) triggers the `mem::compress-file` function.
- Endpoint `/agentmemory/replay/load` (implied) requires a `sessionId` query parameter.
- Authentication is handled via `middleware::api-auth` or manual `checkAuth` calls.

## Concepts
- API Triggers
- HTTP Middleware
- Agent Isolation
- Input Validation
- TypeScript

## Files
- `/Users/davec/MCP_Local/agentmemory/src/triggers/api.ts`

_Importance: 4 · Confidence: 1_
