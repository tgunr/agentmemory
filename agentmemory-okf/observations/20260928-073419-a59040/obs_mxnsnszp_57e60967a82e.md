---
type: CommandRun
title: Check Hermes cron jobs
description: Listing scheduled tasks via terminal
resource: agentmemory://observation/obs_mxnsnszp_57e60967a82e
tags: ["cron job", "hermes gateway", "mixed sys.modules", "email-inbox-triage", "commandrun"]
timestamp: 2026-12-14T21:38:09.157875+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user inspected the status of the "Important-mail monitor" cron job. The output reveals that while the job is running, the system is in a potentially inconsistent state because gateways were not restarted after a code update.

## Facts
- Command executed: `date; hermes cron list | grep -A8 "Important-mail monitor"`
- The "Important-mail monitor" job is scheduled to run every 30 minutes (`*/30 * * * *`)
- The job uses the `email-inbox-triage` skill
- A warning indicates a previous `hermes update` did not restart gateways, potentially leading to mixed sys.modules

## Concepts
- cron job
- hermes gateway
- mixed sys.modules
- email-inbox-triage

## Files
- `/Users/davec`

_Importance: 5 · Confidence: 1_
