---
type: CommandRun
title: hermes cron incidents CLI argument error
description: Attempted to pass incident ID directly instead of using list/ack action
resource: agentmemory://observation/obs_mummosli_b98a3240df69
tags: ["CLI argument parsing", "hermes cron incidents", "commandrun"]
timestamp: 2026-09-29T12:04:04.414048+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The user attempted to retrieve or acknowledge a specific incident by passing its ID directly to `hermes cron incidents`, but the CLI expects an action subcommand (`list` or `ack`) before the optional incident ID. The command failed with exit code 2 due to incorrect argument ordering.

## Facts
- Command executed: hermes cron incidents 4146a8cc1cca
- Error: argument incident_action: invalid choice: '4146a8cc1cca' (choose from 'list', 'ack')
- Expected usage: hermes cron incidents [-h] [--state {detected,alerted,resolved,closed}] [{list,ack}] [incident_id]
- Valid incident actions: list, ack
- Exit code: 2
- Timestamp: 2026-09-29T12:04:04.414048+00:00

## Concepts
- CLI argument parsing
- hermes cron incidents

_Importance: 3 · Confidence: 1_
