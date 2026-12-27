---
type: CommandRun
title: Grep for /agentmemory/facets routes in built index.mjs
description: Searched dist/index.mjs for app.get/app.post facet endpoints; returned empty
resource: agentmemory://observation/obs_mthm0nvt_1bc4a167a8de
tags: ["Express.js route registration", "static bundle inspection", "commandrun"]
timestamp: 2026-08-31T19:06:45.351527+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 3
confidence: 1
---
# Summary

Ran a grep against the compiled agentmemory bundle to enumerate any Express-style app.get/app.post routes under /agentmemory/facets. The command succeeded but returned no matches, indicating either no facet routes exist in this build or they are registered differently.

## Facts
- Command: grep -o 'app\.\(get\|post\)("/agentmemory/facets[^"]*"' ~/MCP_Local/agentmemory/dist/index.mjs | sort -u
- Exit code: 0, output empty, no errors
- No matching facet route registrations found in the built bundle

## Concepts
- Express.js route registration
- static bundle inspection

## Files
- `~/MCP_Local/agentmemory/dist/index.mjs`

_Importance: 3 · Confidence: 1_
