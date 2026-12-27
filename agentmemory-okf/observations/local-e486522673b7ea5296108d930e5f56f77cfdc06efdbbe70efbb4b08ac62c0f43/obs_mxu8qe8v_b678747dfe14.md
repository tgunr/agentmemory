---
type: CommandRun
title: Remove hermes cron job backup-system-monthly-check
description: hermes --profile systems cron remove 90fe00e4e84b
resource: agentmemory://observation/obs_mxu8qe8v_b678747dfe14
tags: ["hermes CLI", "cron job management", "cron job removal", "commandrun"]
timestamp: 2026-12-19T09:54:40.927022+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

A hermes cron job named backup-system-monthly-check with ID 90fe00e4e84b was removed using the systems profile. The terminal command executed successfully on the user device with exit code 0 after 2306ms.

## Facts
- Command: cd ~ && hermes --profile systems cron remove 90fe00e4e84b 2&>1 | tail -3
- Removed job: backup-system-monthly-check (ID: 90fe00e4e84b)
- Exit code: 0, status: ok, duration: 2306ms
- Device: user, profile: systems

## Concepts
- hermes CLI
- cron job management
- cron job removal

_Importance: 4 · Confidence: 1_
