---
type: CommandRun
title: Explored ~/.hermes cron task directory structure
description: Terminal command listing Hermes agent home and cron subdirectory
resource: agentmemory://observation/obs_my2elb5k_bfea7333a9de
tags: ["cron job scheduling", "Hermes agent system", "task queue database", "commandrun"]
timestamp: 2026-12-25T03:00:50.744372+00:00
source: agentmemory
session_id: local-0113c5ea1fdfa3c6e4801e0bd21b9c9a75549fb8c154830127ea667b525a0429
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to inspect the ~/.hermes directory and its cron subdirectory. The output reveals a Hermes AI agent installation with a cron-based task scheduler backed by SQLite databases (executions.db, deliveries.db) and a jobs.json configuration. This discovery establishes the location and structure of the cron task system used by the agent.

## Facts
- Command: ls -la ~/.hermes/ and ls -lat ~/.hermes/cron and find for cron files
- Status: ok, duration_ms: 602, no error
- Task ID: cron:4146a8cc1cca:b8be18f6a18a4641920a92c7001bfea8
- Tool call ID: call_e2c340cd0400a650a905eb28
- ~/.hermes/cron contains executions.db (1MB), jobs.json (21KB), deliveries.db, usage_audit.jsonl, ticker files
- ~/.hermes contains .env, .env.backups, .git, .curator_backups, .hermes_history

## Concepts
- cron job scheduling
- Hermes agent system
- task queue database

## Files
- `~/.hermes/cron`
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/usage_audit.jsonl`

_Importance: 5 · Confidence: 1_
