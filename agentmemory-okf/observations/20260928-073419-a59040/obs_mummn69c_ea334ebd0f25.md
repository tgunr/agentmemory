---
type: CommandRun
title: Check recent runs of Hermes cron job 4146a8cc1cca
description: Inspected run history for a builtin cron job; one active run found
resource: agentmemory://observation/obs_mummn69c_ea334ebd0f25
tags: ["hermes cron", "cron job run history", "scheduler monitoring", "定时任务", "commandrun"]
timestamp: 2026-09-29T12:02:48.812165+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The agent queried the Hermes cron run history for job 4146a8cc1cca with a limit of 10, and the job currently has a single run in "running" state sourced from the builtin scheduler, started at 06:56:49 local time (-05:00). This indicates the job is actively executing and has no prior completed runs returned by the query. Useful for confirming whether a cron job is currently in flight versus completed.

## Facts
- Command: hermes cron runs 4146a8cc1cca --limit 10 (timeout 60s)
- Exit code 0, no error
- Only one run returned: id 059615d01da0425f9b191301aa129ae5
- Run status is "running" for job=4146a8cc1cca
- Run source=builtin, started 2026-09-29T06:56:49.051883-05:00

## Concepts
- hermes cron
- cron job run history
- scheduler monitoring
- 定时任务

_Importance: 3 · Confidence: 1_
