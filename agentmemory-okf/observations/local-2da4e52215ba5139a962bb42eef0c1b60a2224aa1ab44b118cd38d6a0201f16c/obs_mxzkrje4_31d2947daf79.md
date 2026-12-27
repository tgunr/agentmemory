---
type: CommandRun
title: Listed ~/.hermes/cron directory contents
description: Cron task listing scheduled job files and state
resource: agentmemory://observation/obs_mxzkrje4_31d2947daf79
tags: ["cron job management", "~/.hermes/cron", "scheduled tasks", "state persistence", "commandrun"]
timestamp: 2026-12-23T03:30:20.524775+00:00
source: agentmemory
session_id: local-2da4e52215ba5139a962bb42eef0c1b60a2224aa1ab44b118cd38d6a0201f16c
importance: 4
confidence: 1
---
# Summary

A terminal command listed the contents of the Hermes cron directory, revealing scheduled job files, state databases, JSON state files, and backup files. The command executed successfully with no errors, providing inventory of cron-managed tasks and their persistence files.

## Facts
- Command: ls ~/.hermes/cron | grep -v '^\.fire' | head -40
- Duration: 118ms, exit code 0, no error
- Files include jobs.json with backups (20260805, 20260823, 20261005, 20261215, disable-kilo-models, disable-mail), email-inbox-triage and email-triage state files
- Database files: deliveries.db, executions.db, notepad.db; state files: dispatch_held.json, persisted_error_recoveries.jsonl, usage_audit.jsonl
- Task ID: cron:4146a8cc1cca:41e1741f5aa54a09833835770ddfee6a

## Concepts
- cron job management
- ~/.hermes/cron
- scheduled tasks
- state persistence

## Files
- `~/.hermes/cron`

_Importance: 4 · Confidence: 1_
