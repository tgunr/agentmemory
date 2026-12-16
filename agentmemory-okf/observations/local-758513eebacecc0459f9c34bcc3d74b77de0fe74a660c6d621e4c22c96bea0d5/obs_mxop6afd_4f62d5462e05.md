---
type: CommandRun
title: List Hermes cron jobs
description: Checking scheduled jobs in the 'free' profile
resource: agentmemory://observation/obs_mxop6afd_4f62d5462e05
tags: ["cron jobs", "gateway restart", "mixed sys.modules", "hermes update", "commandrun"]
timestamp: 2026-12-15T12:48:19.273497+00:00
source: agentmemory
session_id: local-758513eebacecc0459f9c34bcc3d74b77de0fe74a660c6d621e4c22c96bea0d5
importance: 5
confidence: 1
---
# Summary

The user attempted to list cron jobs for the 'free' profile, which is currently empty. The command output revealed a critical system state where gateways need a restart to synchronize with recent code updates.

## Facts
- Command `hermes cron list --profile free` returned no scheduled jobs.
- System warning: A previous `hermes update` was not followed by a gateway restart.
- Gateways might be serving mixed `sys.modules` due to the pending restart.

## Concepts
- cron jobs
- gateway restart
- mixed sys.modules
- hermes update

_Importance: 5 · Confidence: 1_
