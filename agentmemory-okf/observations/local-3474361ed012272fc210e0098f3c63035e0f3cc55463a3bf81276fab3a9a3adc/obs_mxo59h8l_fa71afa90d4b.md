---
type: CommandRun
title: Inspect Hermes cron and job configuration
description: Listing directory contents and parsing jobs.json
resource: agentmemory://observation/obs_mxo59h8l_fa71afa90d4b
tags: ["cron job scheduling", "task orchestration", "state management", "plugin architecture", "commandrun"]
timestamp: 2026-12-15T03:30:55.749513+00:00
source: agentmemory
session_id: local-3474361ed012272fc210e0098f3c63035e0f3cc55463a3bf81276fab3a9a3adc
importance: 5
confidence: 1
---
# Summary

The user executed a complex command to audit the Hermes cron directory, find inbox/triage related files, and inspect the current job definitions. This provides visibility into the automation lifecycle and task scheduling within the Hermes environment.

## Facts
- Directory ~/.hermes/cron contains executions.db, jobs.json, and usage_audit.jsonl
- jobs.json defines scheduled tasks like "Daily Unfinished-Session Audit" using scripts (e.g., unfinished_session_audit.py)
- System uses various state files for email triage and inbox management (e.g., email-inbox-triage.state.json)
- Multiple plugin configurations exist in ~/.hermes/hermes-agent/plugin-catalog/

## Concepts
- cron job scheduling
- task orchestration
- state management
- plugin architecture

## Files
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/executions.db`
- `~/.hermes/hermes-agent/plugin-catalog/`

_Importance: 5 · Confidence: 1_
