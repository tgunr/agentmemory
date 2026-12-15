---
type: discovery
title: Explore Hermes cron directories and configuration
description: Listing files in ~/.hermes to locate cron jobs and job definitions
resource: agentmemory://observation/obs_mxo34dyy_f0a99c7f7113
tags: ["cron job management", "job scheduler", "audit logging", "database-backed executions", "discovery"]
timestamp: 2026-12-15T02:30:59.002026+00:00
source: agentmemory
session_id: local-bed1688028f232f10b01eae46db8f7cc489b398590092dceaa6598c5d458cbad
importance: 5
confidence: 1
---
# Summary

The user explored the ~/.hermes directory to map out the cron architecture. This revealed key files for job definitions (jobs.json), execution tracking (executions.db), and a history of retired or skeleton cron configurations.

## Facts
- Active cron jobs are defined in ~/.hermes/jobs.json
- Execution history is stored in ~/.hermes/executions.db
- Usage auditing is logged in ~/.hermes/usage_audit.jsonl
- Retired cron configurations exist under ~/.hermes/_retired/
- Session request dumps for cron are located in ~/.hermes/sessions/

## Concepts
- cron job management
- job scheduler
- audit logging
- database-backed executions

## Files
- `~/.hermes/jobs.json`
- `~/.hermes/executions.db`
- `~/.hermes/usage_audit.jsonl`
- `~/.hermes/_retired/`

_Importance: 5 · Confidence: 1_
