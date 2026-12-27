---
type: CommandRun
title: Listed ~/.hermes/cron directory contents
description: Terminal command listing cron automation files and subdirectories
resource: agentmemory://observation/obs_my038pj9_1351e4cab5ad
tags: ["cron job management", "hermes automation", "task automation", "commandrun"]
timestamp: 2026-12-23T12:07:34.725248+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect the Hermes cron automation directory structure and contents. The listing revealed job databases, state files, backups, and subdirectories for admissions and email-inbox-triage workflows, indicating an active cron-based task automation system.

## Facts
- Command: ls -la ~/.hermes/cron/ | grep -i -v "fire-"; then listed admissions/ and email-inbox-triage/
- Exit code: 0, no error, duration 137ms
- Directory /home/davec/.hermes/cron/ contains admissions/, email-inbox-triage/, external-workers/, output/ subdirectories
- Key files: deliveries.db, executions.db, jobs.json, jobs.ticker files, email-triage-state.json, dispatch_held.json, catch_up_occurrences, persisted_error_recoveries.jsonl, usage_audit.jsonl
- Multiple jobs.json backup files dated from Aug 2026 through Dec 2026
- admissions/ contains one JSON file: afd916a507678ceaf2903a6934cb79840337168ffcf334f927441d7729585bfa.json
- email-inbox-triage/ contains last_run.txt
- Task ID: cron:3ab5b1d9245e:4603b3aff5e742cb8fa191b00372567e

## Concepts
- cron job management
- hermes automation
- task automation

## Files
- `/home/davec/.hermes/cron/`

_Importance: 4 · Confidence: 1_
