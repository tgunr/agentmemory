---
type: FileRead
title: Read Hermes Cron Jobs Configuration
description: Inspecting scheduled tasks in jobs.json
resource: agentmemory://observation/obs_mta0ltyg_fbd809326b88
tags: ["cron job scheduling", "configuration drift", "inference configuration", "Hermes cron", "fileread"]
timestamp: 2026-08-26T11:32:58.212070+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_063013
importance: 5
confidence: 1
---
# Summary

The system read the Hermes cron configuration file to check the status of scheduled jobs. It revealed that the agentmemory-okf-mirror job is currently failing because its inference configuration drifted from the original settings, requiring a manual pin to resume.

## Facts
- The file contains a list of scheduled cron jobs managed by Hermes.
- Job "6be6f050b670" (Daily Unfinished-Session Audit) is a no_agent script running 'unfinished_session_audit.py'.
- Job "9dfd463ca7d0" (agentmemory-okf-mirror) failed with a RuntimeError due to configuration drift.
- Drift error details: provider 'nous' changed to 'custom' and model 'tencent/hy3:free' changed to '/users/davec/mcp_local/turboquant-mlx-work/qwen3-14b-tq4'.
- The error suggests using `hermes cron edit [id] --provider [provider] --model [model]` to fix the drift.

## Concepts
- cron job scheduling
- configuration drift
- inference configuration
- Hermes cron

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
