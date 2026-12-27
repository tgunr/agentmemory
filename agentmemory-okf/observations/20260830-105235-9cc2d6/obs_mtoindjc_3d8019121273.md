---
type: discovery
title: Hermes cron jobs listed via terminal
description: Ran `hermes cron list` to inspect scheduled tasks
resource: agentmemory://observation/obs_mtoindjc_3d8019121273
tags: ["cron scheduler", "Hermes cron jobs", "scheduled tasks", "no-agent script mode", "discovery"]
timestamp: 2026-09-05T15:06:49.778493+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A terminal command listed active Hermes cron jobs, revealing six scheduled tasks including nightly index updates, morning briefings, email triage, and a 5-minute usage-meter script. All jobs completed successfully on their last runs with on-time dispatch, indicating the scheduler is operating normally.

## Facts
- Six active cron jobs were listed by the Hermes scheduler
- nightly-okf-index runs daily at 3:17 AM CDT using skill kilo-agentmemory-integration
- Morning briefing runs daily at 8:00 AM CDT using skill google-workspace
- Important-mail monitor runs every 30 minutes using skill email-inbox-triage
- Evening wind-down runs daily at 9:00 PM CDT
- Workday start reminder runs at 9:00 AM CDT on weekdays (Mon-Fri)
- Kilo usage meter runs every 5 minutes via script kilo_usage.py in no-agent mode
- All listed jobs show successful last runs (ok) and on-time dispatch

## Concepts
- cron scheduler
- Hermes cron jobs
- scheduled tasks
- no-agent script mode

_Importance: 3 · Confidence: 1_
