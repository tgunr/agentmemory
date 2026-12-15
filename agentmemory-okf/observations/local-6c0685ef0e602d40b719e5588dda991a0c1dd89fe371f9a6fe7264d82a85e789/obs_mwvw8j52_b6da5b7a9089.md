---
type: Error
title: Mirror script execution failed
description: Execution of mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mwvw8j52_b6da5b7a9089
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "error"]
timestamp: 2026-11-25T09:00:42.086586+00:00
source: agentmemory
session_id: local-6c0685ef0e602d40b719e5588dda991a0c1dd89fe371f9a6fe7264d82a85e789
importance: 6
confidence: 1
---
# Summary

The mirror script failed after three attempts due to an HTTP 405 error when trying to reach the local export endpoint. This suggests the export method being used is not supported by the server at port 3111.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- HTTP Status: 405 Method Not Allowed
- Target URL: http://127.0.0.1:3111/agentmemory/export

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- agentmemory export

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
