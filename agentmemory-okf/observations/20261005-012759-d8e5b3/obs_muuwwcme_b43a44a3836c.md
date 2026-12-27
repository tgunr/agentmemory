---
type: FileRead
title: Cron job failure report: hermes-conversations-okf-mirror
description: Nightly OKF mirror export job failed with connection error
resource: agentmemory://observation/obs_muuwwcme_b43a44a3836c
tags: ["cron job", "OKF mirror export", "scheduler failure", "fileread"]
timestamp: 2026-10-05T07:12:02.531508+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

A scheduled cron job (hermes-conversations-okf-mirror) failed during its nightly run. The job exports Hermes conversation sessions from state.db into an OKF plain-text bundle and gzip archive, but a connection error occurred in the scheduler's final response handling, causing the run to be recorded as failed.

## Facts
- Job ID: 4b310d35c4fd
- Run time: 2026-10-04 03:05:22 UTC
- Schedule: 0 3 * * * (daily at 3:00 AM)
- Script: /Users/davec/.hermes/scripts/hermes-okf-mirror.sh
- Export source: ~/.hermes/state.db conversation sessions
- Export destination: /Users/davec/data/hermes-okf/bundle
- Error: RuntimeError: Connection error in scheduler.py line 2019
- Status marked as FAILED in output file

## Concepts
- cron job
- OKF mirror export
- scheduler failure

## Files
- `/Users/davec/.hermes/cron/output/4b310d35c4fd/2026-10-04_03-05-22.md`

_Importance: 5 · Confidence: 1_
