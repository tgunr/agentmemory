---
type: CommandRun
title: Paused Important-mail monitor cron job via hermes CLI
description: Terminal command executed successfully with exit code 0
resource: agentmemory://observation/obs_mx7h5xlc_08245dfca689
tags: ["cron job scheduling", "hermes CLI", "job pause", "commandrun"]
timestamp: 2026-12-03T11:32:00.720952+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The hermes CLI was used to pause the "Important-mail monitor" cron job (ID 4146a8cc1cca). After pausing, the job was confirmed via list and grep, showing it runs every 30 minutes with local, email, and bot-chat delivery. This state change suspends future executions without deleting the job definition.

## Facts
- Executed: hermes cron pause 4146a8cc1cca followed by listing and grepping for Important-mail monitor
- Job ID: 4146a8cc1cca, Name: Important-mail monitor
- Schedule: */30 * * * *, Repeat: infinite, Next run: 2026-12-03T06:00:00-06:00
- Delivery targets: local, email, bot-chat:default
- Command completed successfully with exit code 0 and no error

## Concepts
- cron job scheduling
- hermes CLI
- job pause

_Importance: 5 · Confidence: 1_
