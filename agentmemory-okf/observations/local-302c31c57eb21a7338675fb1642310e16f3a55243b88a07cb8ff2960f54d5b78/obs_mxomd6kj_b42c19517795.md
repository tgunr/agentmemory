---
type: Error
title: Mirror script failure: Export Timeout
description: Execution of mirror-okf.sh failed during chunked export
resource: agentmemory://observation/obs_mxomd6kj_b42c19517795
tags: ["chunked export", "HTTP timeout", "agentmemory export", "data mirroring", "error"]
timestamp: 2026-12-15T11:29:42.019359+00:00
source: agentmemory
session_id: local-302c31c57eb21a7338675fb1642310e16f3a55243b88a07cb8ff2960f54d5b78
importance: 6
confidence: 1
---
# Summary

The automated mirroring script failed after three attempts because the export endpoint timed out while trying to fetch a chunk of 500 sessions. This indicates a performance bottleneck or timeout issue in the agentmemory export service when handling session collections.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error type: RuntimeError: EXPORT_FAILED
- Root cause: TimeoutError during HTTP request to http://127.0.0.1:3111/agentmemory/export
- Target collection: sessions (maxSessions=500)
- The error occurred during the 3rd of 3 attempts in fetch_adaptive/fetch_page

## Concepts
- chunked export
- HTTP timeout
- agentmemory export
- data mirroring

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
