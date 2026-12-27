---
type: CommandRun
title: Check Hermes cron schedule for nightly-okf-index
description: Terminal command listing cron job details filtered by job ID
resource: agentmemory://observation/obs_mxu9lgap_92f2ecbc542a
tags: ["cron job scheduling", "Hermes CLI", "commandrun"]
timestamp: 2026-12-19T10:18:49.921514+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 3
confidence: 1
---
# Summary

A terminal command was run to retrieve scheduling details for a Hermes cron job identified by ID df2ba22a5941. The job named nightly-okf-index runs daily at 3:17 AM with the next execution scheduled for 2026-12-20T03:17:00-06:00. The command completed successfully with exit code 0.

## Facts
- Command executed: cd /home/davec && hermes cron list 2>&1 | grep -A6 'df2ba22a5941' | grep -E 'Name|Schedule|Next run'
- Cron job name: nightly-okf-index
- Schedule: 17 3 * * *
- Next run: 2026-12-20T03:17:00-06:00
- Exit code: 0, status: ok, duration: 5548ms

## Concepts
- cron job scheduling
- Hermes CLI

## Files
- `/home/davec`

_Importance: 3 · Confidence: 1_
