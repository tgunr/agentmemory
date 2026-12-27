---
type: file_edit
title: Change default bind address in API docs
description: imgtagplus API documentation updated
resource: agentmemory://observation/obs_muokof6j_21fa3116a6a4
tags: ["FastAPI bind address configuration", "environment variable override", "network interface binding", "API documentation", "file_edit"]
timestamp: 2026-09-30T20:43:20.152260+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 4
confidence: 1
---
# Summary

The default bind address in the imgtagplus API documentation was changed from loopback-only to all interfaces, with environment variables added for override control. This makes the service more accessible by default while preserving a loopback-only option via IMGTAGPLUS_LOOPBACK=1.

## Facts
- Changed default bind address from `127.0.0.1:5000` to `0.0.0.0:5000` (all interfaces)
- Added `IMGTAGPLUS_HOST` environment variable to override bind address
- Added `IMGTAGPLUS_LOOPBACK=1` to bind `127.0.0.1` only
- File modified: /Users/davec/Desktop/DXF/imgtagplus/docs/API.md
- Patch applied successfully

## Concepts
- FastAPI bind address configuration
- environment variable override
- network interface binding
- API documentation

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/docs/API.md`

_Importance: 4 · Confidence: 1_
