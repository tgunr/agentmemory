---
type: CommandRun
title: Inspect Hermes Cron Job Status
description: Checking recent cron run history and latest output for job 9dfd463ca7d0
resource: agentmemory://observation/obs_mxomtwb0_ff7a9370d041
tags: ["cron job monitoring", "RuntimeStoreError", "data export", "hermes cron", "commandrun"]
timestamp: 2026-12-15T11:42:41.868031+00:00
source: agentmemory
session_id: local-10904522578afd83c51336b57455aa15f699cc2033353e646e4d6991109be198
importance: 4
confidence: 1
---
# Summary

The user executed a complex shell command to filter and view the history of Hermes cron runs. The output reveals several recent failures due to 'invalid_params' in the RuntimeStore, followed by a successful execution that processed a significant amount of graph and memory data.

## Facts
- Job 9dfd463ca7d0 had multiple failures with error: RuntimeStoreError: invalid_params
- Latest successful run (2026-12-15) exported: sessions=10494, observations=63675, memories=7778, graphNodes=33976
- Cron output files are stored in ~/.hermes/cron/output/9dfd463ca7d0/

## Concepts
- cron job monitoring
- RuntimeStoreError
- data export
- hermes cron

## Files
- `~/.hermes/cron/output/9dfd463ca7d0/2026-12-15_05-42-33.md`

_Importance: 4 · Confidence: 1_
