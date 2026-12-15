---
type: discovery
title: Inspect Hermes Cron Jobs and Directory
description: Exploration of ~/.hermes/cron/ configuration and state
resource: agentmemory://observation/obs_mxolc8q7_dec7ef34ce9b
tags: ["cron job scheduling", "automated maintenance", "inbox triage", "OKF mirroring", "discovery"]
timestamp: 2026-12-15T11:00:58.543694+00:00
source: agentmemory
session_id: local-89fa554ae3dcddd199c44c8b456b713db13f310d25e94a64a6a9d9d977bdabee
importance: 5
confidence: 1
---
# Summary

The user inspected the Hermes cron directory to understand the automated task scheduling system. This revealed a variety of maintenance, mirroring, and user-facing briefing tasks managed via jobs.json.

## Facts
- Directory contains jobs.json, several .bak files, and sqlite databases (executions.db, deliveries.db, notepad.db)
- cron jobs include: Daily Unfinished-Session Audit, agentmemory-okf-mirror, hermes-conversations-okf-mirror, nightly-okf-index, Morning briefing, Important-mail monitor, and Evening wind-down
- Important-mail monitor (4146a8cc1cca) runs every 30 minutes to triage inbox messages
- OKF mirroring tasks exist for maintenance and state export

## Concepts
- cron job scheduling
- automated maintenance
- inbox triage
- OKF mirroring

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/executions.db`

_Importance: 5 · Confidence: 1_
