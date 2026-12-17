---
type: FileRead
title: Read server.py API endpoints
description: Examining FastAPI routing and tag mutation logic
resource: agentmemory://observation/obs_muqimv9o_0572add683c2
tags: ["FastAPI", "sidecar files", "rate limiting", "REST API design", "tag mutation", "fileread"]
timestamp: 2026-10-02T05:21:40.809441+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

The user read a segment of the backend server implementation to understand how image tags are retrieved and modified. This reveals the architectural pattern of using a "sidecar" file to manage tag state and a centralized mutation wrapper.

## Facts
- The server uses FastAPI for its API implementation.
- Endpoints include /api/taxonomy, /api/tags, /api/tags/user, /api/tags/override, and /api/tags/delete.
- A shared helper function `_mutate_tags` handles the boilerplate for validation, loading, mutation, and saving sidecar files.
- Rate limiting is applied to all endpoints using `_check_rate_limit`.
- Mutation logic handles `user_tags`, `user_deletions`, and `user_overrides` within a sidecar data structure.

## Concepts
- FastAPI
- sidecar files
- rate limiting
- REST API design
- tag mutation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
