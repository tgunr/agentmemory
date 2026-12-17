---
type: FileRead
title: Read server.py API endpoints
description: Inspecting FastAPI routes and tag mutation logic
resource: agentmemory://observation/obs_muqinzz8_5b43d48ffac7
tags: ["FastAPI", "rate limiting", "sidecar pattern", "tag mutation", "taxonomy", "fileread"]
timestamp: 2026-10-02T05:22:33.568914+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

The user read a segment of server.py to understand the API implementation for image tagging. This reveals how the system handles taxonomy, tag retrieval, and various mutation operations like user tags and overrides using a sidecar file pattern.

## Facts
- The server uses FastAPI with rate limiting per client IP via _check_rate_limit.
- Endpoint /api/taxonomy returns a summary of axes, keys, labels, and precedence.
- Endpoint /api/tags returns effective tags for a specific image path.
- A shared helper _mutate_tags handles the validation, loading, and saving of sidecar tag data.
- Mutation logic supports user tags (/api/tags/user), overrides (/api/tags/override), and deletions.
- User tags supersede deletions for the same axis.

## Concepts
- FastAPI
- rate limiting
- sidecar pattern
- tag mutation
- taxonomy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`

_Importance: 5 · Confidence: 1_
