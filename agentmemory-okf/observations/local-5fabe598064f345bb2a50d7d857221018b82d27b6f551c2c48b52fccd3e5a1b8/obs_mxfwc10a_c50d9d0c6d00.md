---
type: file_edit
title: Patched log rotation script to replace xargs with while-read loop
description: Edited /Users/davec/.agentmemory/rotate-agentmemory-logs.sh archive cleanup logic
resource: agentmemory://observation/obs_mxfwc10a_c50d9d0c6d00
tags: ["log rotation", "while read loop", "xargs", "shell scripting", "archive cleanup", "file_edit"]
timestamp: 2026-12-09T08:58:48.730228+00:00
source: agentmemory
session_id: local-5fabe598064f345bb2a50d7d857221018b82d27b6f551c2c48b52fccd3e5a1b8
importance: 4
confidence: 1
---
# Summary

An edit was made to the agentmemory log rotation script to change archive deletion from xargs to a safe while-read loop, avoiding word-splitting issues with filenames. The script keeps only the newest KEEP archives per log stream and now exits with status 0.

## Facts
- Modified file: /Users/davec/.agentmemory/rotate-agentmemory-logs.sh
- Replaced `xargs -r rm -f` with a `while IFS= read -r f; do rm -f "$f"; done` loop for deleting old rotated logs
- Cleanup targets compressed archives matching ${LOG_DIR}/agentmemory.stdout.*.log.gz and agentmemory.stderr.*.log.gz
- Keeps only the newest KEEP archives per log, deleting older ones via `tail -n +$((KEEP+1))`
- Added `exit 0` at end of script for explicit success exit status
- Patch applied successfully; lint skipped (no linter for .sh files)

## Concepts
- log rotation
- while read loop
- xargs
- shell scripting
- archive cleanup

## Files
- `/Users/davec/.agentmemory/rotate-agentmemory-logs.sh`

_Importance: 4 · Confidence: 1_
