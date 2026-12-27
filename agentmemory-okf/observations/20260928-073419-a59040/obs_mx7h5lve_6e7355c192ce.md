---
type: CommandRun
title: Checked Important-mail monitor cron job via hermes CLI
description: Post-tool-call output showing cron job status and last execution
resource: agentmemory://observation/obs_mx7h5lve_6e7355c192ce
tags: ["cron job scheduling", "hermes CLI", "email-inbox-triage", "task monitoring", "commandrun"]
timestamp: 2026-12-03T11:31:45.530168+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 2
confidence: 1
---
# Summary

A terminal command was run to inspect the Important-mail monitor cron job using the hermes CLI. The job runs every 30 minutes, triggers the email-inbox-triage skill, and delivers to local, email, and bot-chat channels. Its last execution completed successfully and on schedule.

## Facts
- Command executed: hermes cron list | grep -A8 "Important-mail monitor"
- Cron job name: Important-mail monitor
- Schedule: */30 * * * * (every 30 minutes)
- Repeat mode: infinite
- Next run: 2026-12-03T06:00:00-06:00
- Delivery channels: local, email, bot-chat:default
- Associated skill: email-inbox-triage
- Last run: 2026-12-03T05:31:25.893834-06:00, status ok, dispatched on time
- Execution ID: b271c1d7e2b54c2a8ab1c8da8b5f9f59
- Command exit code: 0, no error

## Concepts
- cron job scheduling
- hermes CLI
- email-inbox-triage
- task monitoring

## Files
- `hermes cron`

_Importance: 2 · Confidence: 1_
