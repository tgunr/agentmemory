---
type: CommandRun
title: Edit Hermes cron job
description: Updating mail monitor cron configuration
resource: agentmemory://observation/obs_mxop04dd_1bbce78b2ced
tags: ["cron job", "hermes cron", "email-inbox-triage", "automation", "commandrun"]
timestamp: 2026-12-15T12:43:31.489517+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The agent executed a terminal command to update a specific Hermes cron job using a prompt stored in a temporary file. This modifies the 'Important-mail monitor' task which handles email inbox triage.

## Facts
- Command used: hermes cron edit 4146a8cc1cca
- Prompt source: /tmp/hermes-mail-monitor-prompt.txt
- Cron ID: 4146a8cc1cca
- Current cron schedule: */30 * * * * (every 30 minutes)
- Current skill: email-inbox-triage
- Working directory: /Users/davec

## Concepts
- cron job
- hermes cron
- email-inbox-triage
- automation

## Files
- `/tmp/hermes-mail-monitor-prompt.txt`

_Importance: 5 · Confidence: 1_
