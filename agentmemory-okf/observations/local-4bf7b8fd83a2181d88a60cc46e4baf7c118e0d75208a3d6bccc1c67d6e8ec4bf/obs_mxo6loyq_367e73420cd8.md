---
type: FileRead
title: Read Hermes cron jobs configuration
description: Inspecting /Users/davec/.hermes/cron/jobs.json
resource: agentmemory://observation/obs_mxo6loyq_367e73420cd8
tags: ["cron schedule", "task orchestration", "job configuration", "GatewayRPCError", "fileread"]
timestamp: 2026-12-15T04:08:25.250134+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 3
confidence: 1
---
# Summary

The user read a portion of the Hermes cron jobs configuration file to inspect scheduled tasks. This allows for auditing job settings, schedules, and recent execution statuses like failures or lateness.

## Facts
- The file contains a list of scheduled cron jobs for the Hermes system.
- Identified job "Important-mail monitor" (ID: 4146a8cc1cca) with a 30-minute cron schedule (*/30 * * * *).
- The "Important-mail monitor" job uses the "email-inbox-triage" skill and model "kilo-auto/free".
- The job's last failure was a "GatewayRPCError: invalid_params" on 2026-12-14.

## Concepts
- cron schedule
- task orchestration
- job configuration
- GatewayRPCError

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
