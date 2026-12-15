---
type: Error
title: Mirror script failed due to HTTP 405 error
description: Execution of mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mwunovky_4c38057b3992
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "error"]
timestamp: 2026-11-24T12:13:41.986528+00:00
source: agentmemory
session_id: local-7c69e502b658bc3a0f39ea908be28b81eed8845fadb928d3c0819e8a67c2f1ee
importance: 6
confidence: 1
---
# Summary

The mirror script failed after three attempts to perform a chunked export. The failure is caused by an HTTP 405 error when attempting to POST or access the /agentmemory/export endpoint on the local server.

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
