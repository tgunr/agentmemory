---
type: file_write
title: Create pagination probe script for export endpoint
description: Writes /tmp/probe-paginate.sh to test paginated exports
resource: agentmemory://observation/obs_mt5lkrto_c1e67410ce10
tags: ["pagination", "export endpoint", "curl probe", "file_write"]
timestamp: 2026-08-23T09:21:09.851043+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 3
confidence: 1
---
# Summary

A probe script was created to exercise the export endpoint's pagination by issuing two requests with maxSessions=500 at offsets 0 and 500, printing session counts, hasMore, total, and output path. This helps verify pagination behavior and total session handling without modifying production data.

## Facts
- Script written to /tmp/probe-paginate.sh (1122 bytes)
- Reads AGENTMEMORY_SECRET from ~/.agentmemory/.env
- POSTs to http://127.0.0.1:3111/agentmemory/export with maxSessions=500 at offsets 0 and 500
- Parses JSON response for sessions, pagination.hasMore, pagination.total, and path

## Concepts
- pagination
- export endpoint
- curl probe

## Files
- `/tmp/probe-paginate.sh`

_Importance: 3 · Confidence: 1_
