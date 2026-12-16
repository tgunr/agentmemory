---
type: discovery
title: System automation inspection
description: Investigating crontabs, LaunchAgents, and Hermes cron jobs
resource: agentmemory://observation/obs_mxovyi0i_56143dfda571
tags: ["crontab", "LaunchAgents", "automation jobs", "Hermes cron", "discovery"]
timestamp: 2026-12-15T15:58:13.170464+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

The system was inspected to identify scheduled tasks and automation hooks. This revealed the presence of macOS LaunchAgents, standard crontab entries, and a custom Hermes cron system used for job execution and briefing outputs.

## Facts
- Crontab contains a sync-startup script running every 5 minutes.
- LaunchAgents include several hermes-related plists: basic-memory-obsidian-backfill, gateway, webui-watchdog, and webui.
- Hermes cron directory contains various job files, including email-inbox-triage and executions.db.
- grep for 'morning.brief' identified several backup jobs and historical output logs in ~/.hermes/cron/output/.

## Concepts
- crontab
- LaunchAgents
- automation jobs
- Hermes cron

## Files
- `~/.hermes/cron/`
- `~/Library/LaunchAgents/`

_Importance: 4 · Confidence: 1_
