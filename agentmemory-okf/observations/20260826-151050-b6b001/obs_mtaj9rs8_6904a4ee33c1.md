---
type: CommandRun
title: Inspected dist/index.mjs routes and livez health endpoint
description: Searched for project routes and verified /agentmemory/livez behavior with and without auth
resource: agentmemory://observation/obs_mtaj9rs8_6904a4ee33c1
tags: ["health check endpoint", "livez", "agentmemory service", "project routes", "commandrun"]
timestamp: 2026-08-26T20:15:28.229991+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to search dist/index.mjs for agentmemory/mcp project-related routes and to probe the livez health endpoint. No explicit project route patterns were found, though "projects" appears twice in the file. The livez endpoint returns a healthy status (vector size 2113, viewerPort 3113) identically with and without an authorization header, indicating no auth is required for this health check.

## Facts
- Grep for agentmemory/mcp project routes in dist/index.mjs returned no matching route lines
- "projects" appears at lines 174 and 14897 in dist/index.mjs
- GET http://localhost:3111/agentmemory/livez without auth returns {"service":"agentmemory","status":"ok","vector":{"size":2113},"viewerPort":3113,"viewerSkipped":false}
- Same livez response returned with authorization header - endpoint does not require authentication
- Vector size is 2113, viewer port is 3113, viewerSkipped is false

## Concepts
- health check endpoint
- livez
- agentmemory service
- project routes

## Files
- `dist/index.mjs`

_Importance: 4 · Confidence: 1_
