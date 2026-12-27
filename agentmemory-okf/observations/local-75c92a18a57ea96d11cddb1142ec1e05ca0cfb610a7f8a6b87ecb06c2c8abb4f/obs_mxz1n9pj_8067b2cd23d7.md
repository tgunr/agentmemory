---
type: CommandRun
title: Read Hermes kanban and delegation config
description: Python script extracted config values and listed kanban DB files
resource: agentmemory://observation/obs_mxz1n9pj_8067b2cd23d7
tags: ["YAML configuration", "kanban", "delegation", "Hermes orchestrator", "commandrun"]
timestamp: 2026-12-22T18:35:08.647614+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A Python heredoc script read ~/.hermes/config.yaml and printed the kanban and delegation configuration sections, then listed kanban database files. The command succeeded with exit code 0, revealing the Hermes orchestrator settings including spawn limits, auto-decomposition, and delegation depth.

## Facts
- Config read from ~/.hermes/config.yaml
- kanban: max_spawn=4, auto_decompose=True, default_assignee='default', dispatch_in_gateway=True, max_in_progress=4, orchestrator_profile='default'
- delegation: max_concurrent_children=10, max_spawn_depth=1, orchestrator_enabled=True
- Kanban DB at /home/davec/.hermes/kanban.db (1,298,432 bytes)
- Kanban directory at /home/davec/.hermes/kanban contains attachments and boards subdirectories
- Command exit code 0, no error; auto-approved via saved 'always' approval

## Concepts
- YAML configuration
- kanban
- delegation
- Hermes orchestrator

## Files
- `~/.hermes/config.yaml`
- `/home/davec/.hermes/kanban.db`
- `/home/davec/.hermes/kanban/`

_Importance: 5 · Confidence: 1_
