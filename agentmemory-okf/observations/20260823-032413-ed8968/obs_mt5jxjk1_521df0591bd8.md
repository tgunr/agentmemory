---
type: CommandRun
title: Inspect Hermes cron jobs status
description: Read /Users/davec/.hermes/cron/jobs.json
resource: agentmemory://observation/obs_mt5jxjk1_521df0591bd8
tags: ["cron jobs", "Hermes scheduler", "commandrun"]
timestamp: 2026-08-23T08:35:06.430512+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 2
confidence: 1
---
# Summary

Queried the Hermes cron jobs file to review scheduled jobs. All four jobs (Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index) report ok status and deliver locally; three use tencent/hy3:free as model snapshot.

## Facts
- 4 cron jobs listed, all with last_status=ok
- Daily Unfinished-Session Audit: id=6be6f050b670, deliver=local, no model snapshot
- agentmemory-okf-mirror: id=9dfd463ca7d0, deliver=local, model=tencent/hy3:free
- hermes-conversations-okf-mirror: id=4b310d35c4fd, deliver=local, model=tencent/hy3:free
- nightly-okf-index: id=df2ba22a5941, deliver=local, model=tencent/hy3:free

## Concepts
- cron jobs
- Hermes scheduler

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 2 · Confidence: 1_
