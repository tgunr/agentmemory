---
type: CommandRun
title: Verify Hermes Agent installation and cron module
description: Confirm hermes CLI availability and cron package contents
resource: agentmemory://observation/obs_mtoio5oq_fe07cfb9d3e1
tags: ["Hermes Agent", "cron scheduling", "job execution lifecycle", "commandrun"]
timestamp: 2026-09-05T15:07:26.279815+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 2
confidence: 1
---
# Summary

The command confirmed the Hermes Agent v0.21.0 installation is present and functional, with its cron subsystem containing job management, execution tracking, delivery queue, incidents handling, and lifecycle guard modules.

## Facts
- hermes binary located at /Users/davec/.hermes/hermes-agent/venv/bin/hermes
- Hermes Agent version v0.21.0 (2026.8.31), upstream 006b1beb, local b41e80da (+16 carried commits)
- Install directory: /Users/davec/.hermes/hermes-agent
- Cron module exists at /Users/davec/.hermes/hermes-agent/cron with files: AGENTS.md, __init__.py, blueprint_catalog.py, delivery_queue.py, executions.py, incidents.py, jobs.py, lifecycle_guard.py, monitor.py

## Concepts
- Hermes Agent
- cron scheduling
- job execution lifecycle

## Files
- `/Users/davec/.hermes/hermes-agent/cron/jobs.py`
- `/Users/davec/.hermes/hermes-agent/cron/executions.py`
- `/Users/davec/.hermes/hermes-agent/cron/delivery_queue.py`
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`
- `/Users/davec/.hermes/hermes-agent/cron/monitor.py`
- `/Users/davec/.hermes/hermes-agent/cron/incidents.py`
- `/Users/davec/.hermes/hermes-agent/cron/blueprint_catalog.py`

_Importance: 2 · Confidence: 1_
