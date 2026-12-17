---
type: CommandRun
title: Unpin Hermes cron job
description: Executing hermes cron edit via terminal
resource: agentmemory://observation/obs_mxq7dil1_9677d057ed23
tags: ["cron job management", "Hermes scheduler", "job unpinning", "commandrun"]
timestamp: 2026-12-16T14:05:35.701038+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

The user unpinned a specific Hermes cron job named 'Important-mail monitor'. The operation was successful, but the system indicates that a gateway restart or update may be required to apply changes.

## Facts
- Command executed: hermes cron edit 4146a8cc1cca --unpin
- Job ID: 4146a8cc1cca
- Job Name: Important-mail monitor
- Job Schedule: */30 * * * * (every 30 minutes)
- Job Skills: email-inbox-triage
- Job Working Directory: /Users/davec
- System suggests running `hermes update` or `hermes gateway restart` after changes

## Concepts
- cron job management
- Hermes scheduler
- job unpinning

## Files
- `/Users/davec`

_Importance: 5 · Confidence: 1_
