---
type: FileRead
title: Read Hermes Cron Jobs Configuration
description: Inspecting scheduled automation tasks in jobs.json
resource: agentmemory://observation/obs_mtzds6xq_e38d2d6fd873
tags: ["cron scheduling", "automated background jobs", "agent automation", "fileread"]
timestamp: 2026-09-13T05:36:04.375728+00:00
source: agentmemory
session_id: 20260913_003358_913bc6
importance: 3
confidence: 1
---
# Summary

The agent read the Hermes cron configuration file to understand the existing automated background tasks. This provides context on recurring audits and mirroring processes currently managed by the system.

## Facts
- The file is located at /Users/davec/.hermes/cron/jobs.json
- Job 'Daily Unfinished-Session Audit' (id: 6be6f050b670) runs via unfinished_session_audit.py at 02:00 daily.
- Job 'agentmemory-okf-mirror' (id: 9dfd463ca7d0) uses model 'nousresearch/hermes-3-llama-3.1-405b:free' and executes a bash script to mirror OKF.
- Jobs include metadata for scheduling (cron), status, last run time, and delivery method.

## Concepts
- cron scheduling
- automated background jobs
- agent automation

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
