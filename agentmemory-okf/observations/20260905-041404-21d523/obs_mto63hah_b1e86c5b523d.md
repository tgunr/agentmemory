---
type: discovery
title: List Scheduled Cron Jobs
description: Inspecting hermes/cron scheduled tasks
resource: agentmemory://observation/obs_mto63hah_b1e86c5b523d
tags: ["cron jobs", "context window", "inference configuration drift", "model pinning", "discovery"]
timestamp: 2026-09-05T09:15:26.148992+00:00
source: agentmemory
session_id: 20260905_041404_21d523
importance: 6
confidence: 1
---
# Summary

The user listed scheduled cron jobs to diagnose system issues. Several jobs are failing due to an insufficient context window for the qwen3:14b model and one job is skipped due to a configuration drift in the global inference settings.

## Facts
- Job 'agentmemory-okf-mirror' and others are failing with ValueError: Model qwen3:14b context window (40,960) is below the required 64,000 tokens.
- Job 'Morning briefing' failed due to inference config drift (provider 'nous' -> 'kilocode'; model 'tencent/hy3:free' -> 'kilo-auto/frontier') and requires pinning.
- 'Daily Unfinished-Session Audit' is running successfully.

## Concepts
- cron jobs
- context window
- inference configuration drift
- model pinning

## Files
- `unfinished_session_audit.py`

_Importance: 6 · Confidence: 1_
