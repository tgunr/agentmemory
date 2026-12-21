---
type: Search
title: Tag API routes and state helpers found in server.py
description: Searched imgtagplus server.py for tag management endpoints and state functions
resource: agentmemory://observation/obs_muqie2pc_e70789930d16
tags: ["REST API routes", "tag state management", "sidecar files", "imgtagplus", "search"]
timestamp: 2026-10-02T05:14:50.542446+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

A pattern search located tag-related code in the imgtagplus server module. The results reveal two sidecar state management helper functions (_load_tag_state, _save_tag_state) and six REST endpoints covering taxonomy retrieval, tag listing, user tag updates, overrides, deletions, and deletion reset. This establishes the core tag management surface of the API.

## Facts
- File searched: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- Found 8 total matches across helper functions and API routes
- _load_tag_state defined at line 338
- _save_tag_state defined at line 362
- GET /api/taxonomy route at line 400
- GET /api/tags route at line 409
- PUT /api/tags/user route at line 435
- PUT /api/tags/override route at line 456
- PUT /api/tags/delete route at line 483
- POST /api/tags/reset-deletion route at line 510

## Concepts
- REST API routes
- tag state management
- sidecar files
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
