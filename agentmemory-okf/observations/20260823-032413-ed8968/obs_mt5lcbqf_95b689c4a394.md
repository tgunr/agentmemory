---
type: file_edit
title: Patch mirror-okf.sh export fetch: GET→POST with file-path response
description: /Volumes/AI/agentmemory-hooks/mirror-okf.sh
resource: agentmemory://observation/obs_mt5lcbqf_95b689c4a394
tags: ["HTTP POST pagination", "temp-file response pattern", "corpus export merge", "iii worker", "file_edit"]
timestamp: 2026-08-23T09:14:35.747418+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 6
confidence: 1
---
# Summary

The mirror export step was rewritten to match the iii worker's new export contract: pagination params must be sent via POST (GET-with-query returns 404), and the response now contains a local temp-file path rather than the corpus body, since the worker cannot stream MB-scale responses over HTTP. Each chunk is read from disk, merged, and its temp file unlinked.

## Facts
- Changed export request from GET with query params to POST with JSON body {"maxSessions": CHUNK, "offset": offset}
- Added Content-Type: application/json header to Authorization header
- Server now responds with { path } pointing to a local temp file instead of streaming JSON body
- Script reads the temp file locally, merges sessions/observations/globals per chunk, then unlinks the temp file
- GET-with-query 404s on this iii build, motivating the POST switch
- Response error field and missing path are now handled explicitly with RuntimeError
- Import os added for file existence check and unlink

## Concepts
- HTTP POST pagination
- temp-file response pattern
- corpus export merge
- iii worker

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
