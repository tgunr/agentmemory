---
type: Error
title: mirror-okf.sh chunked export failed with HTTP 500
description: First export chunk to local agentmemory service returned 500 after 3 retries
resource: agentmemory://observation/obs_mt5kxgp8_6fd5e61e1905
tags: ["chunked export", "agentmemory service", "HTTP 500", "mirror script", "error"]
timestamp: 2026-08-23T09:03:02.344029+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 5
confidence: 1
---
# Summary

The mirror-okf.sh script attempted a chunked export from the local agentmemory service at 127.0.0.1:3111, but the first request (maxSessions=500, offset=0) returned HTTP 500 after exhausting 3 retries, aborting the export with exit code 1.

## Facts
- Script /Volumes/AI/agentmemory-hooks/mirror-okf.sh was invoked
- Python fetch_page failed at lines 21/26 of embedded stdin script
- EXPORT_FAILED attempt 3/3: HTTP 500 for http://127.0.0.1:3111/agentmemory/export?maxSessions=500&offset=0
- Chunked export aborted on first chunk
- Process exited with code 1

## Concepts
- chunked export
- agentmemory service
- HTTP 500
- mirror script

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
