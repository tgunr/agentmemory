---
type: CommandRun
title: Inspect Hermes Cron Jobs
description: Analyzing scheduled jobs and mail-related automation in ~/.hermes/cron
resource: agentmemory://observation/obs_mxovyqze_7ec485741119
tags: ["cron jobs", "IMAP email monitoring", "automated briefings", "task scheduling", "commandrun"]
timestamp: 2026-12-15T15:58:24.794731+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

The user executed a complex shell command to parse and filter cron jobs in the Hermes system. This was done to identify automation tasks related to email and briefings to understand the system's background scheduled processes.

## Facts
- Jobs are stored in ~/.hermes/cron/jobs.json
- An "Important-mail monitor" job runs every 30 minutes using himalaya IMAP at /opt/homebrew/bin/him
- "Morning briefing" job integrates Google Workspace (Gmail/Calendar) via google-workspace skill
- Other jobs include Daily Unfinished-Session Audit, agentmemory-okf-mirror, and GPU price monitor

## Concepts
- cron jobs
- IMAP email monitoring
- automated briefings
- task scheduling

## Files
- `~/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
