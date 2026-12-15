---
type: FileRead
title: Read imgtagplus/server.py API endpoints
description: Inspecting tag mutation logic in the FastAPI server
resource: agentmemory://observation/obs_muqjijnc_d1a5627d9c13
tags: ["FastAPI", "sidecar file pattern", "tag mutation logic", "REST API design", "fileread"]
timestamp: 2026-10-02T05:46:18.741279+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 4
confidence: 1
---
# Summary

The user inspected a portion of the server.py file to understand how the API handles tag mutations. This reveals the logic for user tags, overrides, and sidecar management for deletions.

## Facts
- The server provides endpoints for user tags, overrides, and deletions via @app.put.
- PUT /api/tags/user: Assigns a user tag and handles deletions of the same axis.
- PUT /api/tags/override: Overwrites an existing axis value with a new key and optional reason.
- PUT /api/tags/delete: Marks an axis for deletion in the sidecar to suppress re-derived tags.
- Mutations are wrapped in a _mutate_tags helper function.

## Concepts
- FastAPI
- sidecar file pattern
- tag mutation logic
- REST API design

## Files
- `imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
