---
type: CommandRun
title: Inspect Hermes cron job status and logs
description: Running hermes cron runs and listing monitor schedules
resource: agentmemory://observation/obs_mxnseg7g_eb051f80d130
tags: ["cron job scheduling", "RuntimeStoreError", "module hot-reloading issues", "hermes gateway restart", "commandrun"]
timestamp: 2026-12-14T21:30:52.684115+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 6
confidence: 1
---
# Summary

The command was used to diagnose the 'Important-mail monitor' cron job. It revealed a runtime error and a critical system state warning indicating that the gateways need a restart to synchronize with newly pulled code.

## Facts
- Cron job 'Important-mail monitor' failed its last execution (2026-12-14T15:30:33) with `RuntimeStoreError: invalid_params`
- System warning: Gateways may be serving mixed sys.modules because a previous `hermes update` did not restart them
- Job ID 4146a8cc1cca shows mixed results: one failed with `invalid_params`, one `interrupted`, and two completed

## Concepts
- cron job scheduling
- RuntimeStoreError
- module hot-reloading issues
- hermes gateway restart

_Importance: 6 · Confidence: 1_
