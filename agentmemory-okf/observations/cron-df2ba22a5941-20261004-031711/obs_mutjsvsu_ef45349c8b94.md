---
type: CommandRun
title: Run nightly OKF index script
description: Executing Hermes nightly indexing script via bash
resource: agentmemory://observation/obs_mutjsvsu_ef45349c8b94
tags: ["nightly cron job", "indexing script", "OKF", "commandrun"]
timestamp: 2026-10-04T08:17:39.579199+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20261004_031711
importance: 3
confidence: 1
---
# Summary

The nightly OKF indexing script was executed using a bash command. Although the script returned a successful exit code, no output was captured in the tail of the command.

## Facts
- Command executed: bash /Users/davec/.hermes/scripts/nightly_okf_index.sh
- Command output was empty
- Exit code: 0

## Concepts
- nightly cron job
- indexing script
- OKF

## Files
- `/Users/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 3 · Confidence: 1_
