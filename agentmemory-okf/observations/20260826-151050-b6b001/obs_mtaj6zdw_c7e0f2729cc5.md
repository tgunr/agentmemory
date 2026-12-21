---
type: CommandRun
title: Health/projects endpoint probes on agentmemory service return unauthorized
description: curl checks against localhost:3111/agentmemory returned 401 and empty bodies
resource: agentmemory://observation/obs_mtaj6zdw_c7e0f2729cc5
tags: ["agentmemory API", "health endpoint", "authorization header", "401 unauthorized", "MCP project listing", "curl endpoint probing", "commandrun"]
timestamp: 2026-08-26T20:13:18.113692+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 5
confidence: 1
---
# Summary

The agent probed the local agentmemory HTTP service to confirm it was running and to enumerate available projects via the MCP project-listing endpoint. The health check returned an "unauthorized" error and both authenticated project endpoints returned empty bodies, indicating the supplied credentials are invalid or insufficient. This blocks discovery of projects/tools through the HTTP API and suggests the agent needs valid auth credentials or must use the MCP transport directly.

## Facts
- Command used curl with 5s timeout against http://localhost:3111/agentmemory/health, /projects, and /mcp/projects
- /agentmemory/health responded with {"error":"unauthorized"}
- /agentmemory/projects returned an empty body
- /agentmemory/mcp/projects returned an empty body
- An Authorization header was supplied to the latter two endpoints but still produced no data
- Overall shell exit code was 0 despite the unauthorized/empty responses
- Even the health endpoint requires authentication, so no unauthenticated liveness probe is available

## Concepts
- agentmemory API
- health endpoint
- authorization header
- 401 unauthorized
- MCP project listing
- curl endpoint probing

## Files
- `http://localhost:3111/agentmemory/health`
- `http://localhost:3111/agentmemory/projects`
- `http://localhost:3111/agentmemory/mcp/projects`

_Importance: 5 · Confidence: 1_
