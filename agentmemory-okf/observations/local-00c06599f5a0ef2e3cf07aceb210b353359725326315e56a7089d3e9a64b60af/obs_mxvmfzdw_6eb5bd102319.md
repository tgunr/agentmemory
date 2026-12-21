---
type: CommandRun
title: agentmemory mirror-okf export timed out
description: Cron task ran mirror-okf.sh with a 300s timeout and exited 124
resource: agentmemory://observation/obs_mxvmfzdw_6eb5bd102319
tags: ["agentmemory export", "state_store.db", "HTTP paging", "scope file", "command timeout", "background execution", "commandrun"]
timestamp: 2026-12-20T09:06:15.908465+00:00
source: agentmemory
session_id: local-00c06599f5a0ef2e3cf07aceb210b353359725326315e56a7089d3e9a64b60af
importance: 5
confidence: 1
---
# Summary

The mirror-okf script attempted an agentmemory export, encountered a missing/unreadable scope file under state_store.db, and switched to HTTP paging. The paging operation exceeded the 300-second foreground timeout, so the export did not complete. This indicates the export needs a longer/background run or resolution of the scope file/state store access issue.

## Facts
- Command: bash /beta/ai/agentmemory-hooks/mirror-okf.sh with timeout=300; it exited with code 124 after 300s.
- Direct export failed because scope file mem%3Asessions.bin was unreadable/missing at /home/davec/data/agentmemory/data/state_store.db/mem%3Asessions.bin: [Errno 2] No such file or directory.
- The tool fell back to HTTP paging after the direct export failure, but paging did not complete before the 300s timeout.
- Tool output suggested raising timeout (foreground max 600s) or running with background=true and notify_on_complete=true.
- Task ID: cron:9dfd463ca7d0:788a990a126446d08ed71ee1f7db9eb2; tool call ID: call_98e47719bf9f48089ce6ed3e.

## Concepts
- agentmemory export
- state_store.db
- HTTP paging
- scope file
- command timeout
- background execution

## Files
- `/beta/ai/agentmemory-hooks/mirror-okf.sh`
- `/home/davec/data/agentmemory/data/state_store.db/mem%3Asessions.bin`

_Importance: 5 · Confidence: 1_
