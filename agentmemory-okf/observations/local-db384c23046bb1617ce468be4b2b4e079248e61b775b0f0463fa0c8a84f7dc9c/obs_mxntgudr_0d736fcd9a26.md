---
type: discovery
title: Inspect Hermes Cron Email Triage State and Jobs
description: Examining state files and job configurations for email triage tasks
resource: agentmemory://observation/obs_mxntgudr_0d736fcd9a26
tags: ["cron job state", "email triage", "watermark tracking", "job scheduling", "discovery"]
timestamp: 2026-12-14T22:00:43.983007+00:00
source: agentmemory
session_id: local-db384c23046bb1617ce468be4b2b4e079248e61b775b0f0463fa0c8a84f7dc9c
importance: 4
confidence: 1
---
# Summary

The user inspected the state and configuration files for the email triage cron jobs to understand the last execution status and job parameters. This revealed the operational history of the email scanning logic and the specific configuration for the daily morning briefing job.

## Facts
- email-inbox-triage.state.json shows last_run_utc as 2026-08-29T16:30:31Z with 10 messages scanned.
- email-triage-state.json indicates a baseline mode scan on 2026-08-23 checking iCloud and Google accounts.
- email-triage-lastrun contains a watermark with query_date=2026-08-29 and account=default.
- The 'Morning briefing' job is scheduled via cron (0 8 * * *) and is currently enabled/scheduled.
- The 'Morning briefing' job uses model 'kilo-auto/frontier' and delivers via email and bot-chat.

## Concepts
- cron job state
- email triage
- watermark tracking
- job scheduling

## Files
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/email-triage-lastrun`
- `~/.hermes/cron/inbox_triage_lastrun`
- `~/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
