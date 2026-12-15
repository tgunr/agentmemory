---
type: Error
title: Mirror script failure: HTTP 405 on export
description: Execution of mirror-okf.sh failed during chunked export
resource: agentmemory://observation/obs_mxk6rqsk_df739912e970
tags: ["HTTP 405 Method Not Allowed", "chunked export", "mirroring script", "error"]
timestamp: 2026-12-12T09:02:02.852594+00:00
source: agentmemory
session_id: local-6cb6c9a4738a20431b1472b3b960cb4f79b8753577270fef26c9bd7ad92cf408
importance: 6
confidence: 1
---
# Summary

The mirror script failed after three attempts to perform a chunked export. The server at localhost:3111 returned an HTTP 405 error, indicating the requested export method is not allowed on that endpoint.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- HTTP Status: 405 Method Not Allowed
- Target URL: http://127.0.0.1:3111/agentmemory/export

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- mirroring script

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
