---
type: CommandRun
title: Run hermes cron jobs
description: Executing scheduled hermes tasks via terminal
resource: agentmemory://observation/obs_mxot3b0k_62c812e03b97
tags: ["cron jobs", "gateway restart", "mixed sys.modules", "hermes update", "distributed systems consistency", "commandrun"]
timestamp: 2026-12-15T14:37:58.532923+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user attempted to run specific cron jobs via the hermes CLI. The command output revealed a critical warning regarding inconsistent gateway states due to a pending restart required after a code update, which could lead to module version mismatches.

## Facts
- Command executed: `hermes cron runs 4146a8cc1cca --limit 2`
- Warning detected: Previous `hermes update` pulled new code but gateways were not restarted.
- Potential issue: Gateways may be serving mixed sys.modules (pre-update and post-update code).
- Current running job: eba94db9312846168efd05c0ebeb6812 (delivery=-, job=4146a8cc1cca)
- Scheduler restarted unexpectedly after a previous owner exited without a durable terminal state.

## Concepts
- cron jobs
- gateway restart
- mixed sys.modules
- hermes update
- distributed systems consistency

## Files
- `N/A`

_Importance: 5 · Confidence: 1_
