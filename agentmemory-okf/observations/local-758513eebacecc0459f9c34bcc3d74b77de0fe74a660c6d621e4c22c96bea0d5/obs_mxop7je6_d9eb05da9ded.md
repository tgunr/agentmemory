---
type: CommandRun
title: List cron jobs for kilo profile
description: Running hermes cron list with grep
resource: agentmemory://observation/obs_mxop7je6_d9eb05da9ded
tags: ["cron jobs", "gateway restart", "module version mismatch", "hermes update", "commandrun"]
timestamp: 2026-12-15T12:49:17.550805+00:00
source: agentmemory
session_id: local-758513eebacecc0459f9c34bcc3d74b77de0fe74a660c6d621e4c22c96bea0d5
importance: 5
confidence: 1
---
# Summary

The user attempted to list cron jobs related to 'kilo'. The command revealed an active skill 'kilo-agentmemory-integration' but also triggered a system warning regarding outdated running gateways that need a restart to sync with new code.

## Facts
- Command executed: hermes cron list --profile default | grep -i kilo
- Found skill: kilo-agentmemory-integration
- Warning: Previous `hermes update` pulled new code but gateways were not restarted
- System warning: Gateways may be serving pre-update modules (mixed sys.modules)

## Concepts
- cron jobs
- gateway restart
- module version mismatch
- hermes update

_Importance: 5 · Confidence: 1_
