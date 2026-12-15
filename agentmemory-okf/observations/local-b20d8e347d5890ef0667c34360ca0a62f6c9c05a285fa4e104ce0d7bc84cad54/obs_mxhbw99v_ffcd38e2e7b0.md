---
type: CommandRun
title: Mirror script failed with HTTP 405
description: Execution of mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mxhbw99v_ffcd38e2e7b0
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "commandrun"]
timestamp: 2026-12-10T09:02:12.979342+00:00
source: agentmemory
session_id: local-b20d8e347d5890ef0667c34360ca0a62f6c9c05a285fa4e104ce0d7bc84cad54
importance: 6
confidence: 1
---
# Summary

The mirror script failed after three attempts because the export endpoint returned an HTTP 405 error. This indicates that the HTTP method used by the script is not supported by the local agentmemory service.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- HTTP Status 405 (Method Not Allowed) encountered at http://127.0.0.1:3111/agentmemory/export
- Failure occurred during the chunked export process

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- agentmemory export

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
