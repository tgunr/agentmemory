---
type: CommandRun
title: Cron job queried: Important-mail monitor
description: Terminal command read /Users/davec/.hermes/cron/jobs.json
resource: agentmemory://observation/obs_my3v312e_6e3e3c2d98af
tags: ["cron job scheduling", "Hermes cron jobs configuration", "trabajo cron programado", "commandrun"]
timestamp: 2026-12-26T03:30:17.510882+00:00
source: agentmemory
session_id: local-d8230507a9598e6f39e3852ae9a39ef8a71931990606a9169d4e45a4b6708ea5
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to inspect the Hermes cron jobs configuration file at /Users/davec/.hermes/cron/jobs.json, filtering for jobs mentioning 'inbox'. The query returned the 'Important-mail monitor' job, which runs every 30 minutes and is currently enabled. This confirms an active recurring mail monitoring task exists in the system.

## Facts
- Command used python3 to load jobs.json and filter jobs containing 'inbox'
- Found job id '4146a8cc1cca', name 'Important-mail monitor'
- Schedule is cron expr '*/30 * * * *' (every 30 minutes), enabled: True
- Command exit code 0, no error, duration 128 ms
- Tool call id: call_834e3e329c443f19fd44e993

## Concepts
- cron job scheduling
- Hermes cron jobs configuration
- trabajo cron programado

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
