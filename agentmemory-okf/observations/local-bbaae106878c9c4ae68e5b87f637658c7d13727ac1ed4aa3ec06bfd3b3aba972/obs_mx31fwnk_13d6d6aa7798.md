---
type: Error
title: Mirror script failed with HTTP 405
description: Execution of mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mx31fwnk_13d6d6aa7798
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "error"]
timestamp: 2026-11-30T09:00:47.504786+00:00
source: agentmemory
session_id: local-bbaae106878c9c4ae68e5b87f637658c7d13727ac1ed4aa3ec06bfd3b3aba972
importance: 6
confidence: 1
---
# Summary

The mirror script failed after three attempts because the local export endpoint returned an HTTP 405 error. This indicates that the export request method (likely POST or PUT) is not supported by the server running on port 3111.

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
