---
type: discovery
title: Inspect Hermes cron directory and job configurations
description: Listing files in ~/.hermes/cron/ and searching for job definitions
resource: agentmemory://observation/obs_mxoi46eh_d5b521cdbecf
tags: ["cron jobs", "task scheduling", "system state management", "module version mismatch", "discovery"]
timestamp: 2026-12-15T09:30:43.433295+00:00
source: agentmemory
session_id: local-19f276f14c7daf28f9aaa6ed833c2e8e391aef98c6469c733d6f749d059ad13f
importance: 5
confidence: 1
---
# Summary

The user executed a series of commands to explore the Hermes cron system structure. This revealed the location of job definitions (jobs.json), execution databases, and audit logs, while also highlighting a potential module mismatch issue due to a recent update.

## Facts
- The directory ~/.hermes/cron/ contains jobs.json, executions.db, and various state/audit files.
- Multiple retired cron directories exist in ~/.hermes/_retired/.
- A warning indicates that a previous 'hermes update' may have left gateways running with stale modules.
- The system uses a 'hermes cron list' command to manage scheduled tasks.

## Concepts
- cron jobs
- task scheduling
- system state management
- module version mismatch

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/usage_audit.jsonl`

_Importance: 5 · Confidence: 1_
