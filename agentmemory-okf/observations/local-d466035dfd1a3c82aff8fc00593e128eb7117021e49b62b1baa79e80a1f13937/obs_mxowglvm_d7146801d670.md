---
type: discovery
title: Inspect Morning Briefing Cron Job
description: Reading configuration from jobs.json
resource: agentmemory://observation/obs_mxowglvm_d7146801d670
tags: ["cron job configuration", "google-workspace skill", "credential management", "automation scheduling", "discovery"]
timestamp: 2026-12-15T16:12:17.986217+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

The user executed a python script to filter and inspect the 'Morning briefing' cron job from the hermes jobs configuration. The inspection revealed that the job is currently enabled but has a history of failure due to missing Google Workspace credentials.

## Facts
- Job ID: a9b330e497a5
- Job Name: "Morning briefing"
- Schedule: cron 0 8 * * * (daily at 8:00 AM)
- Model: kilo-auto/frontier
- Last failure reason: missing google_token.json and google_client_secret.json for google-workspace skill
- Next run scheduled for: 2026-12-16T08:00:00-06:00

## Concepts
- cron job configuration
- google-workspace skill
- credential management
- automation scheduling

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
