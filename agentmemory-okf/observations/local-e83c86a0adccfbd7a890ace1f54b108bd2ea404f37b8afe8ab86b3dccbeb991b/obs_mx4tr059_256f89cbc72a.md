---
type: discovery
title: Session Search Results: Morning Briefing Cron Job
description: Retrieving context for scheduled morning briefing task
resource: agentmemory://observation/obs_mx4tr059_256f89cbc72a
tags: ["cron job", "scheduled task", "skill invocation", "morning briefing", "discovery"]
timestamp: 2026-12-01T15:01:00.669168+00:00
source: agentmemory
session_id: local-e83c86a0adccfbd7a890ace1f54b108bd2ea404f37b8afe8ab86b3dccbeb991b
importance: 4
confidence: 1
---
# Summary

The system performed a session search to retrieve the history and instructions for a scheduled morning briefing cron job. It identified that the 'google-workspace' skill is missing, which prevents the execution of the standard daily-briefing procedure.

## Facts
- Task ID: cron:d83aeb5238b5:8592a475d53942dcb22102c7b2648398
- Requested skill 'google-workspace' was not found and skipped.
- The job is a scheduled cron run for a concise morning briefing (calendar, weather, urgent items).
- System instructions require [SILENT] response if nothing is new, or [CRON_FAILURE] if a child fails.
- Current run time context: Tuesday, 2026-12-01 08:00 CST.

## Concepts
- cron job
- scheduled task
- skill invocation
- morning briefing

_Importance: 4 · Confidence: 1_
