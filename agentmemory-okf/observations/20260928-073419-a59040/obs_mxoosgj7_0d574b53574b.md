---
type: Error
title: Terminal command timeout
description: Hermes cron execution failed due to duration limit
resource: agentmemory://observation/obs_mxoosgj7_0d574b53574b
tags: ["command timeout", "cron job", "Hermes cron", "error"]
timestamp: 2026-12-15T12:37:34.003964+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The terminal command attempting to run and inspect a Hermes cron job timed out after 300 seconds. The task was interrupted because the process exceeded the allotted time limit.

## Facts
- Command: hermes cron run 4146a8cc1cca 2&>1 | tail -3; sleep 10; hermes cron runs 4146a8cc1cca --limit 2
- Exit code: 124 (timeout)
- Execution duration: 300,466ms
- Configured timeout: 300s

## Concepts
- command timeout
- cron job
- Hermes cron

_Importance: 3 · Confidence: 1_
