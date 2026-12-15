---
type: discovery
title: Explore Hermes Cron Directory and Jobs
description: Inspecting cron job configurations and directory structure
resource: agentmemory://observation/obs_mxnslvre_51217578184e
tags: ["cron jobs", "task scheduling", "JSON configuration", "Hermes architecture", "discovery"]
timestamp: 2026-12-14T21:36:39.434800+00:00
source: agentmemory
session_id: local-0d04c60c94b5c70764dffe2738a53f81a9d351c32fa565704cc85d7957837812
importance: 5
confidence: 1
---
# Summary

The user inspected the Hermes cron system to understand how scheduled tasks are managed. This revealed the structure of the jobs configuration and identified specific running tasks like session audits and memory mirroring.

## Facts
- Cron jobs are stored in ~/.hermes/cron/
- The primary configuration file is ~/.hermes/cron/jobs.json
- Found job 'Daily Unfinished-Session Audit' (unfinished_session_audit.py) running via cron (0 2 * * *)
- Found job 'agentmemory-okf-mirror' using model 'kilo-auto/free' via 'kilocode' provider
- Directory contains various .db files (deliveries.db, executions.db, notepad.db) and state files

## Concepts
- cron jobs
- task scheduling
- JSON configuration
- Hermes architecture

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`

_Importance: 5 · Confidence: 1_
