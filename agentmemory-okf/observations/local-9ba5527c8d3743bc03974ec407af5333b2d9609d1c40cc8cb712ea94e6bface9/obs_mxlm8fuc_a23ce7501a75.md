---
type: Error
title: Mirror script failure: HTTP 405 on export endpoint
description: Execution of mirror-okf.sh via terminal failed
resource: agentmemory://observation/obs_mxlm8fuc_a23ce7501a75
tags: ["HTTP 405 Method Not Allowed", "chunked export", "API endpoint error", "agentmemory export", "error"]
timestamp: 2026-12-13T09:02:42.228540+00:00
source: agentmemory
session_id: local-9ba5527c8d3743bc03974ec407af5333b2d9609d1c40cc8cb712ea94e6bface9
importance: 6
confidence: 1
---
# Summary

The attempt to run the mirror-okf.sh script failed because the local agentmemory export endpoint returned an HTTP 405 error. This indicates that the export method (likely POST) is not supported by the server at the specified URL, preventing the chunked export from completing.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: HTTP 405 Method Not Allowed for http://127.0.0.1:3111/agentmemory/export
- The failure occurred during a chunked export process (attempt 3/3)
- The error was raised as a RuntimeError in a Python script running via stdin

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- API endpoint error
- agentmemory export

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
