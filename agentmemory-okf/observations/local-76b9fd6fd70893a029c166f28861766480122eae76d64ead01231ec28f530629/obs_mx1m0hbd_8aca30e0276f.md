---
type: CommandRun
title: Mirror script execution failed
description: Running mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mx1m0hbd_8aca30e0276f
tags: ["HTTP 405 Method Not Allowed", "chunked export", "local API error", "commandrun"]
timestamp: 2026-11-29T09:01:07.369905+00:00
source: agentmemory
session_id: local-76b9fd6fd70893a029c166f28861766480122eae76d64ead01231ec28f530629
importance: 5
confidence: 1
---
# Summary

The execution of the mirror script failed because the internal export endpoint returned an HTTP 405 error. This indicates that the request method used by the script is not supported by the server at localhost:3111.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- Cause: HTTP 405 Method Not Allowed for http://127.0.0.1:3111/agentmemory/export
- The export process failed after 3 attempts due to incorrect HTTP method handling at the local endpoint

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- local API error

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
