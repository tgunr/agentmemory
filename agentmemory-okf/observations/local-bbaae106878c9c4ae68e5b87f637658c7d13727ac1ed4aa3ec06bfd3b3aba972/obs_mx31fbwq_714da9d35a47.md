---
type: CommandRun
title: Mirror script failure
description: Execution of mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mx31fbwq_714da9d35a47
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "commandrun"]
timestamp: 2026-11-30T09:00:20.618630+00:00
source: agentmemory
session_id: local-bbaae106878c9c4ae68e5b87f637658c7d13727ac1ed4aa3ec06bfd3b3aba972
importance: 6
confidence: 1
---
# Summary

The mirror script failed due to a 405 Method Not Allowed error when attempting to call the export endpoint on the local agentmemory service. This indicates a mismatch between the export request method and the server's capability or a misconfigured endpoint.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- HTTP Error: 405 Method Not Allowed for http://127.0.0.1:3111/agentmemory/export
- The process failed after 3 attempts during a chunked export operation

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- agentmemory export

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
