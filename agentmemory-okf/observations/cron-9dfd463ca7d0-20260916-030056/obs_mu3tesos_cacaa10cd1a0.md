---
type: CommandRun
title: Execution of mirror-okf.sh failed
description: Running shell script for OKF export
resource: agentmemory://observation/obs_mu3tesos_cacaa10cd1a0
tags: ["shell script error", "temp file collision", "Python FileNotFoundError", "chunked export", "okf export", "commandrun"]
timestamp: 2026-09-16T08:04:37.943961+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20260916_030056
importance: 5
confidence: 1
---
# Summary

The attempt to run the mirror-okf.sh script failed due to temp file collisions in /tmp and a subsequent Python FileNotFoundError. This prevents the chunked export process from completing.

## Facts
- Command: bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh
- mktemp failed due to existing files in /tmp/okf-export-merged-XXXXXX.json and /tmp/okf-export-page-XXXXXX.json
- Python traceback indicates a FileNotFoundError: [Errno 2] No such file or directory: ''
- The script exited with EXPORT_FAILED status

## Concepts
- shell script error
- temp file collision
- Python FileNotFoundError
- chunked export
- okf export

## Files
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/tmp/okf-export-merged-XXXXXX.json`
- `/tmp/okf-export-page-XXXXXX.json`

_Importance: 5 · Confidence: 1_
