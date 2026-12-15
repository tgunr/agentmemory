---
type: CommandRun
title: Mirror script failure
description: Execution of mirror-okf.sh failed via terminal
resource: agentmemory://observation/obs_mx7brcyi_2777ef9ec52f
tags: ["HTTP 405 Method Not Allowed", "chunked export", "agentmemory export", "RuntimeError", "commandrun"]
timestamp: 2026-12-03T09:00:42.714146+00:00
source: agentmemory
session_id: local-5e774cd9a52306e0fa9bf0033ed69af1621b2a73e772e654172332b827780a40
importance: 5
confidence: 1
---
# Summary

The attempt to run the mirror script failed after three retries due to an HTTP 405 error on the local export endpoint. This suggests the export endpoint at 127.0.0.1:3111 does not support the HTTP method being used by the script.

## Facts
- Command executed: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- Error: RuntimeError: EXPORT_FAILED attempt 3/3
- HTTP Error: 405 Method Not Allowed for http://127.0.0.1:3111/agentmemory/export
- The failure occurred during a chunked export process in the fetch_page function

## Concepts
- HTTP 405 Method Not Allowed
- chunked export
- agentmemory export
- RuntimeError

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 5 · Confidence: 1_
