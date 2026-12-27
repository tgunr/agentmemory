---
type: CommandRun
title: Check cron jobs for OKF mirror tasks
description: Current date and matching Hermes cron entries
resource: agentmemory://observation/obs_mu73dsuv_7ab22f4c90ad
tags: ["cron scheduling", "OKF mirror", "agentmemory", "Hermes conversations", "commandrun"]
timestamp: 2026-09-18T15:07:06.195002+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 3
confidence: 1
---
# Summary

Ran the current date and filtered ~/.hermes/cron/jobs.json for OKF-related cron jobs. Found two nightly mirror jobs: the agentmemory mirror has a successful recent run, while the Hermes conversations mirror exports conversation sessions into an OKF bundle. No configuration or code was changed.

## Facts
- Current date/time: Fri Sep 18 10:07:05 CDT 2026
- Command exited successfully with code 0 and no error
- Job "agentmemory-okf-mirror" (id 9dfd463ca7d0) is enabled, scheduled as cron "0 3 * * *", state "scheduled", completed 58 runs, last run 2026-09-18T03:09:44.310596-05:00 with status "ok", next run 2026-09-19T03:00:00-05:00
- Job "hermes-conversations-okf-mirror" (id 4b310d35c4fd) exports ~/.hermes/state.db conversation sessions into /Users/davec/data/hermes-okf/bundle and creates a dated gzip archive

## Concepts
- cron scheduling
- OKF mirror
- agentmemory
- Hermes conversations

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
