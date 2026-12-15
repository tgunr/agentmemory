---
type: discovery
title: Inspect Hermes Cron Jobs
description: Analyzing scheduled jobs and skill configurations
resource: agentmemory://observation/obs_mxnltf1m_27f1abbaa00f
tags: ["cron jobs", "skill configuration", "google-workspace skill", "blocked_config", "discovery"]
timestamp: 2026-12-14T18:26:33.706284+00:00
source: agentmemory
session_id: local-bf17bebd4b4c56c75cd9553c512d11cfd4303ea3cdd81b0e12f8d2689f486a27
importance: 5
confidence: 1
---
# Summary

Executed a python script to parse the Hermes cron jobs configuration. Discovered that the Morning briefing job is blocked due to missing Google Workspace credentials required by its attached skill.

## Facts
- The 'Morning briefing' job (id: a9b330e497a5) is currently failing with status 'blocked_config'.
- Failure reason: missing 'google_token.json' and 'google_client_secret.json' for the 'google-workspace' skill.
- There are 12 total jobs in /Users/davec/.hermes/cron/jobs.json.
- Other jobs like 'Evening wind-down' and 'Workday start reminder' are running successfully (status: ok).

## Concepts
- cron jobs
- skill configuration
- google-workspace skill
- blocked_config

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
