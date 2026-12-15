---
type: CommandRun
title: Mirror script execution failed
description: Execution of mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mxfwfgg8_f2ad165f1661
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "RuntimeError", "commandrun"]
timestamp: 2026-12-09T09:01:28.712605+00:00
source: agentmemory
session_id: local-dd0dcbf679f44ed43d3b5c85cd18fbd9b71ff47a6b0c9b87a82d111f98bf8797
importance: 6
confidence: 1
---
# Summary

The attempt to run the mirror-okf.sh script failed after three attempts. The root cause appears to be an HTTP 405 error when trying to access the export endpoint on the local agentmemory service.

## Facts
- Command run: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- HTTP Error: 405 Method Not Allowed for http://127.0.0.1:3111/agentmemory/export
- The failure occurred during a chunked export process

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- agentmemory export
- RuntimeError

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
