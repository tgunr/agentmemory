---
type: CommandRun
title: Inspect Hermes Cron Jobs
description: Analyzing failing and important scheduled tasks
resource: agentmemory://observation/obs_mxolz9v0_27e470273d2b
tags: ["cron job scheduling", "RuntimeStoreError", "OKF mirror", "automation error debugging", "commandrun"]
timestamp: 2026-12-15T11:18:53.100420+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 6
confidence: 1
---
# Summary

A Python script was executed via terminal to parse the Hermes cron jobs configuration. The inspection revealed that multiple OKF mirror jobs are failing due to a 'RuntimeStoreError: invalid_params', indicating a potential issue with the underlying runtime store or job parameters.

## Facts
- Two jobs, 'agentmemory-okf-mirror' (9dfd463ca7d0) and 'hermes-conversations-okf-mirror' (4b310d35c4fd), are in 'error' state.
- Both failing jobs report the same error: 'RuntimeStoreError: invalid_params'.
- The 'agentmemory-okf-mirror' job executes bash /Volumes/AI/agentmemory-hooks/mirror-okf.sh.
- The 'hermes-conversations-okf-mirror' job executes /Users/davec/.hermes/scripts/hermes-okf-mirror.sh.
- Both jobs have a failure streak and have been running on a nightly cron schedule (0 3 * * *).

## Concepts
- cron job scheduling
- RuntimeStoreError
- OKF mirror
- automation error debugging

## Files
- `~/.hermes/cron/jobs.json`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`
- `/Users/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 6 · Confidence: 1_
