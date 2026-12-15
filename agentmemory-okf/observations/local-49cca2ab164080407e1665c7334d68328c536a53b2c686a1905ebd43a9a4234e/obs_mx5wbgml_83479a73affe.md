---
type: Error
title: Mirroring script failed with HTTP 405
description: Execution of mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mx5wbgml_83479a73affe
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "mirroring script", "error"]
timestamp: 2026-12-02T09:00:40.557237+00:00
source: agentmemory
session_id: local-49cca2ab164080407e1665c7334d68328c536a53b2c686a1905ebd43a9a4234e
importance: 6
confidence: 1
---
# Summary

The mirror script failed after three attempts because the export endpoint at localhost:3111 returned an HTTP 405 error. This indicates that the method used for the chunked export is not supported by the target agentmemory server.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- HTTP status code: 405 (Method Not Allowed) for http://127.0.0.1:3111/agentmemory/export
- The error occurred during a chunked export process in the fetch_page function

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- agentmemory export
- mirroring script

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
