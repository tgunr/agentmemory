---
type: CommandRun
title: Remove Hermes cron job
description: Executing terminal command to delete a specific scheduled task
resource: agentmemory://observation/obs_mxop7av6_c3b0957010a3
tags: ["cron job management", "distributed systems consistency", "gateway restart", "hermes CLI", "commandrun"]
timestamp: 2026-12-15T12:49:06.498472+00:00
source: agentmemory
session_id: local-758513eebacecc0459f9c34bcc3d74b77de0fe74a660c6d621e4c22c96bea0d5
importance: 5
confidence: 1
---
# Summary

The user successfully removed the 'Kilo usage meter' cron job via the hermes CLI. However, the command output warned of a potential mismatch in running modules because gateways were not restarted after a previous update.

## Facts
- Command executed: hermes cron remove 173bdc84c4f1 --profile default
- Removed job: Kilo usage meter (173bdc84c4f1)
- Warning detected: System is in a mixed state where gateways may be serving pre-update modules due to a previous update not being followed by a restart
- Recommended recovery: Run `hermes update` or `hermes gateway restart`

## Concepts
- cron job management
- distributed systems consistency
- gateway restart
- hermes CLI

_Importance: 5 · Confidence: 1_
