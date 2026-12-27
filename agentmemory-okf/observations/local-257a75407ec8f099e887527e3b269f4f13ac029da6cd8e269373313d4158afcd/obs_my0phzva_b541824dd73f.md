---
type: CommandRun
title: Inspect ~/.hermes directory for cron/state/triage files
description: ls of ~/.hermes and ~/.hermes/cron to locate scheduler and state artifacts
resource: agentmemory://observation/obs_my0phzva_b541824dd73f
tags: ["cron scheduler", "email triage state", "SQLite state database", "Hermes gateway", "commandrun"]
timestamp: 2026-12-23T22:30:39.574180+00:00
source: agentmemory
session_id: local-257a75407ec8f099e887527e3b269f4f13ac029da6cd8e269373313d4158afcd
importance: 3
confidence: 1
---
# Summary

Ran ls to survey the Hermes home directory and its cron subdirectory. The listing reveals scheduler lock files, multiple triage state JSON files, gateway state, and a large SQLite state database with WAL, giving a picture of where Hermes persists cron, mail triage, and runtime state.

## Facts
- ~/.hermes contains cron/, state/, and state-snapshots/ directories
- Email triage artifacts present: email-triage-lastrun.txt, email-triage-lastrun.txt.bak, email-triage-state.json, mail-triage-state.json plus backup
- gateway_state.json present in ~/.hermes
- state.db is large (~838MB) with active WAL (~8MB); shared-state.db also present
- ~/.hermes/cron contains numerous .fire-*.lock files indicating scheduled cron job locks
- mini-suspend-state.txt and state.db auto-maintenance/fts rebuild locks present

## Concepts
- cron scheduler
- email triage state
- SQLite state database
- Hermes gateway

## Files
- `~/.hermes/cron`
- `~/.hermes/email-triage-state.json`
- `~/.hermes/mail-triage-state.json`
- `~/.hermes/gateway_state.json`
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
