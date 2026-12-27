---
type: FileRead
title: Nightly log read reveals hermes connection failures
description: read_file on /Users/davec/data/consolidated-okf/nightly.log via post_tool_call hook
resource: agentmemory://observation/obs_my47h5ey_c346ba5aeb9b
tags: ["nightly log", "cron job", "connection refused", "document indexing", "pipeline monitoring", "fileread"]
timestamp: 2026-12-26T09:17:11.722801+00:00
source: agentmemory
session_id: local-81be7335add5d9471b011f22928bcd5c7f93dbfe63ec69812bc98343b5471ace
importance: 4
confidence: 1
---
# Summary

A read_file tool call retrieved the consolidated-okf nightly log, showing document counts growing across three days and successful indexing exits on the first two dates. On 2026-08-14, numerous hermes session fetches failed with connection refused errors, indicating an upstream service outage during that nightly run.

## Facts
- Tool read_file executed successfully (status ok, 46ms)
- Log spans 2026-08-12T01:00:41Z to 2026-08-14T08:17:20Z
- unified_docs grew from 750 to 791; hermes_sessions from 482 to 523; kilo_tasks stayed at 268
- Output bundle at /Users/davec/data/consolidated-okf/bundle
- Indexing runs exited 0 on 2026-08-12 and 2026-08-13
- On 2026-08-14, multiple hermes sessions failed with HTTP 0 [Errno 61] Connection refused

## Concepts
- nightly log
- cron job
- connection refused
- document indexing
- pipeline monitoring

## Files
- `/Users/davec/data/consolidated-okf/nightly.log`

_Importance: 4 · Confidence: 1_
