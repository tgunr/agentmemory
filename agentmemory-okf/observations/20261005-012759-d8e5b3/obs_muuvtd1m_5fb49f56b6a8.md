---
type: CommandRun
title: Listed cron jobs and their statuses
description: Python code queried /Users/davec/.hermes/cron/jobs.json and printed job details
resource: agentmemory://observation/obs_muuvtd1m_5fb49f56b6a8
tags: ["cron jobs", "job scheduler", "provider configuration", "commandrun"]
timestamp: 2026-10-05T06:41:43.495852+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

Executed Python code to read the cron jobs JSON file and print a summary of all scheduled jobs. Several jobs show None status and some report connection errors with the llamacpp provider. This provides visibility into the current state of scheduled cron tasks.

## Facts
- 11 cron jobs were listed with id, name, status, model, provider, model_snapshot, provider_snapshot, consecutive_failures, and last_error
- Jobs with status None include: Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, Morning briefing, Important-mail monitor, Evening wind-down, Workday start reminder, Kilo usage meter, Jev / TypeSafe AI — 1-month revisi
- hermes-conversations-okf-mirror uses model Qwen3.5-0.8B-BF16 with provider llamacpp and has RuntimeError: Connection error
- Important-mail monitor uses model Qwen3.5-0.8B-BF16 with provider llamacpp and has RuntimeError: Connection error
- Exit code was 0, duration 0.17 seconds, kernel session reused

## Concepts
- cron jobs
- job scheduler
- provider configuration

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
