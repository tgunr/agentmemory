---
type: CommandRun
title: Check Hermes cron job status
description: Running `hermes cron runs` to inspect job execution
resource: agentmemory://observation/obs_mxospzl5_2cc4eaf6fe98
tags: ["cron job execution", "RuntimeError provider unresponsiveness", "module staleness", "hermes gateway restart", "commandrun"]
timestamp: 2026-12-15T14:27:37.193827+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The command to inspect cron runs revealed a failure in job 4146a8cc1cca caused by an unresponsive provider. Additionally, a system warning suggests that running gateways may be in an inconsistent state due to unapplied updates.

## Facts
- Job 4146a8cc1cca has one running instance and one failed instance.
- Failed instance (87d272522aa34149b5b4a1577af3773a) triggered a RuntimeError.
- Error: Provider has been unresponsive for 6 consecutive stale attempts.
- Warning: System indicates gateways may be serving stale modules due to a previous `hermes update` without a restart.

## Concepts
- cron job execution
- RuntimeError provider unresponsiveness
- module staleness
- hermes gateway restart

_Importance: 5 · Confidence: 1_
