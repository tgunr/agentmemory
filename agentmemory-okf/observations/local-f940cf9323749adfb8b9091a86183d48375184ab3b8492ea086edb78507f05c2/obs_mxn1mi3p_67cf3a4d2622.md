---
type: CommandRun
title: Mirror OKF script failed
description: Execution of mirror-okf.sh via terminal
resource: agentmemory://observation/obs_mxn1mi3p_67cf3a4d2622
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "bash scripting", "commandrun"]
timestamp: 2026-12-14T09:01:18.757447+00:00
source: agentmemory
session_id: local-f940cf9323749adfb8b9091a86183d48375184ab3b8492ea086edb78507f05c2
importance: 6
confidence: 1
---
# Summary

The mirror-okf.sh script failed after three attempts to perform a chunked export. The failure is caused by an HTTP 405 error when trying to access the agentmemory export endpoint on localhost.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- HTTP Error: 405 Method Not Allowed for http://127.0.0.1:3111/agentmemory/export
- Exit code: 1

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- agentmemory export
- bash scripting

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 6 · Confidence: 1_
