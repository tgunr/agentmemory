---
type: Error
title: Mirror Script Execution Failed
description: Running mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mx4gvlul_36cf9fb9ac84
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "bash script error", "error"]
timestamp: 2026-12-01T09:00:40.413586+00:00
source: agentmemory
session_id: local-cda9f7457ab90e882a0c601b29030685cafd17d595fbbaba527b159ec68ee6b3
importance: 6
confidence: 1
---
# Summary

The attempt to run the mirror script failed because the local agentmemory export endpoint returned an HTTP 405 error. This indicates the export request is using an unsupported HTTP method for the specified URL.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- HTTP Error: 405 Method Not Allowed for http://127.0.0.1:3111/agentmemory/export
- The export process failed after 3 attempts due to an invalid HTTP method on the local export endpoint.

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- agentmemory export
- bash script error

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
