---
type: FileRead
title: Read server.py API routes for taxonomy and tag management
description: Lines 395+ of imgtagplus server.py showing FastAPI endpoints
resource: agentmemory://observation/obs_muqidi08_1b87d9cf152e
tags: ["FastAPI", "REST API", "rate limiting", "sidecar files", "image tagging", "fileread"]
timestamp: 2026-10-02T05:14:23.718150+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Read a section of the imgtagplus FastAPI server.py file showing REST API endpoints for image tagging. The code defines taxonomy and tag retrieval endpoints, a shared mutation helper for write operations, and specific handlers for user tags and overrides, all with IP-based rate limiting and sidecar state management.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py
- GET /api/taxonomy returns full axes/keys/labels/precedence summary with rate limit 100
- GET /api/tags returns effective tags for one image with rate limit 200
- _mutate_tags is a shared write path handling validate, load, mutate, save with rate limit 60
- PUT /api/tags/user assigns a user tag on an axis and supersedes deletions of the same axis
- PUT /api/tags/override overrides current axis value, requires existing value or returns 400
- TaxonomyError is caught and converted to HTTP 400; rate limit exceeded returns HTTP 429

## Concepts
- FastAPI
- REST API
- rate limiting
- sidecar files
- image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 4 · Confidence: 1_
