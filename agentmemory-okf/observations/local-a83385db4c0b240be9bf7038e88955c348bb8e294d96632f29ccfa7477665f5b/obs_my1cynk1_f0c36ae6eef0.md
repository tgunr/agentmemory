---
type: CommandRun
title: Nightly OKF index script timed out
description: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh exceeded 600s timeout
resource: agentmemory://observation/obs_my1cynk1_f0c36ae6eef0
tags: ["cron scheduled task", "timeout handling", "nightly indexing", "background execution", "commandrun"]
timestamp: 2026-12-24T09:27:27.937630+00:00
source: agentmemory
session_id: local-a83385db4c0b240be9bf7038e88955c348bb8e294d96632f29ccfa7477665f5b
importance: 5
confidence: 1
---
# Summary

The nightly OKF indexing script ran for the full 600-second foreground timeout without completing, resulting in exit code 124. The job is a scheduled cron task, so this likely indicates the indexing workload exceeds the available foreground window. It should be rerun in the background with notify_on_complete enabled or given a longer timeout.

## Facts
- Command: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Working directory: /Users/davec/.hermes/scripts
- Duration: 600437 ms (~10 minutes)
- Exit code: 124 (timeout)
- Invoked as cron task: cron:df2ba22a5941:69bf4f81681045a19f7b0e1f1e60b022
- Foreground timeout max is 600s; hint suggests background execution with notify_on_complete

## Concepts
- cron scheduled task
- timeout handling
- nightly indexing
- background execution

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
