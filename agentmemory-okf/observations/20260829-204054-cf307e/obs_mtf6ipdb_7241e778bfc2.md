---
type: Search
title: Search for workspace and authentication logic
description: Searching for API endpoints and auth patterns in Python files
resource: agentmemory://observation/obs_mtf6ipdb_7241e778bfc2
tags: ["API routing", "session authentication", "workspace management", "token verification", "search"]
timestamp: 2026-08-30T02:17:20.868740+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

The search identified relevant routing and authentication logic within the hermes-webui project. Specifically, it located the workspace API endpoints and the session verification mechanism used to enforce authentication.

## Facts
- Found 206 matches for patterns related to /api/workspaces and authentication.
- /api/workspaces and /api/workspaces/suggest are routed in api/routes.py.
- Authentication logic involves checking auth_enabled, onboarding gates, and verifying session cookies.
- API endpoint /api/workspaces/add is handled by _handle_workspace_add.

## Concepts
- API routing
- session authentication
- workspace management
- token verification

## Files
- `/Users/davec/hermes-webui/api/routes.py`

_Importance: 5 · Confidence: 1_
