---
type: CommandRun
title: Inspected Hermes cron directory structure and state files
description: Listed ~/.hermes/cron/ contents including lock files, databases, and email triage state
resource: agentmemory://observation/obs_my46vb6u_db1288f3ff62
tags: ["cron job scheduler", "file-based state management", "lock files", "SQLite database", "email triage", "メールトリアージ", "commandrun"]
timestamp: 2026-12-26T09:00:12.774111+00:00
source: agentmemory
session_id: local-a045fdcc4cfb3a966609d0bdfcfd26eee003f921608076548abe57958c44118e
importance: 4
confidence: 1
---
# Summary

A terminal command listed the Hermes cron directory, revealing a file-based job scheduler with lock files, SQLite databases for deliveries/executions/notepad, jobs.json configuration with backups, and an email triage subsystem with state and last-run tracking files. This matters because it maps the core infrastructure and state persistence mechanism of the cron system.

## Facts
- Command executed: ls -la ~/.hermes/cron/ 2>/dev/null | head -40; echo "=== state files ==="; ls -la ~/.hermes/cron/state 2>/dev/null; find ~/.hermes/cron -name '*triage*' -o -name '*inbox*' 2>/dev/null | head -20
- Tool: terminal, status: ok, duration: 203ms
- Directory /Users/davec/.hermes/cron/ owned by davec:staff
- Lock files present: .fire-*.lock, .jobs.lock, .tick.lock
- SQLite databases: deliveries.db (155648 bytes), executions.db (1097728 bytes), notepad.db (12288 bytes)
- Jobs configuration: jobs.json (21934 bytes) with multiple .bak backups
- Email triage state files: email-triage-state.json, email-triage-lastrun, inbox_triage_lastrun, email-inbox-triage.state.json
- Email triage directory exists: email-inbox-triage/

## Concepts
- cron job scheduler
- file-based state management
- lock files
- SQLite database
- email triage
- メールトリアージ

## Files
- `~/.hermes/cron/`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/notepad.db`
- `~/.hermes/cron/jobs.json`
- `~/.hermes/cron/email-inbox-triage/`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/email-triage-lastrun`
- `~/.hermes/cron/inbox_triage_lastrun`
- `~/.hermes/cron/email-inbox-triage.state.json`

_Importance: 4 · Confidence: 1_
