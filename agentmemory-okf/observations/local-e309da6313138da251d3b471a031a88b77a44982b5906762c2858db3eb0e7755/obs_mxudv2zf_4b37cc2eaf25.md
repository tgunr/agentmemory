---
type: CommandRun
title: Configure Hermes kanban concurrency limits
description: Set max_spawn and max_in_progress to 4 via terminal
resource: agentmemory://observation/obs_mxudv2zf_4b37cc2eaf25
tags: ["Hermes config", "kanban concurrency", "configuration management", "commandrun"]
timestamp: 2026-12-19T12:18:17.691102+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

A terminal command configured Hermes kanban settings by setting max_spawn and max_in_progress to 4 in the user config file. Although Hermes warns these are not recognized config keys, the values were persisted and verified via config get. This adjusts concurrency limits for the kanban system.

## Facts
- Set kanban.max_spawn = 4 in /home/davec/.hermes/config.yaml
- Set kanban.max_in_progress = 4 in /home/davec/.hermes/config.yaml
- Both keys are unrecognized by Hermes but were saved anyway
- Config read-back confirmed both values as 4
- Command exit code 0, duration 32171 ms

## Concepts
- Hermes config
- kanban concurrency
- configuration management

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
