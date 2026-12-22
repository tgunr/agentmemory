---
type: CommandRun
title: Explored Hermes cron directory structure
description: Listed ~/.hermes/cron/ contents via terminal
resource: agentmemory://observation/obs_mxyh4cwz_1b1c4e4a41fa
tags: ["cron job management", "state files", "lock files", "scheduled tasks", "commandrun"]
timestamp: 2026-12-22T09:00:34.019980+00:00
source: agentmemory
session_id: local-5f7a82ebd032be66ecb569a3a03dbf3d26865721f468864c63b63992741ca49a
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of ~/.hermes/cron/, revealing the Hermes cron system's directory structure including lock files, state files, databases, and scheduled task outputs. This exploration shows how cron jobs are organized with their state, locks, and execution history.

## Facts
- Command executed: ls -la ~/.hermes/cron/ 2>/dev/null | head -30; ls ~/.hermes/cron/*/ 2>/dev/null | head -40
- Exit code: 0, duration: 97ms, status: ok, no error
- Directory contains lock files (.fire-*.lock), .jobs.lock, .tick.lock
- Contains deliveries.db, dispatch_held.json, email-triage-state.json
- Subdirectories: admissions, email-inbox-triage, output
- Output directory has timestamped .txt files and task-id-named subdirectories

## Concepts
- cron job management
- state files
- lock files
- scheduled tasks

## Files
- `~/.hermes/cron/`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/dispatch_held.json`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/admissions/`
- `~/.hermes/cron/email-inbox-triage/`
- `~/.hermes/cron/output/`

_Importance: 3 · Confidence: 1_
