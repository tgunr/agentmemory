---
type: CommandRun
title: Listed ~/.hermes/cron and ~/.hermes cache directories
description: Post-tool hook output from terminal listing command
resource: agentmemory://observation/obs_my031rf0_8ccb88e80a56
tags: ["directory listing", "cron jobs", "~/.hermes/cron", "file system inspection", "commandrun"]
timestamp: 2026-12-23T12:02:10.572033+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 5
confidence: 1
---
# Summary

A terminal command listed the contents of ~/.hermes/cron and ~/.hermes/cache to inspect the system's cron job configuration and cache state. The output revealed SQLite databases (deliveries.db, executions.db), jobs.json configuration with backups, email triage state files, lock files, and cache subdirectories for browser-use, delegation, documents, and audio. No errors occurred.

## Facts
- Task ID: cron:3ab5b1d9245e:4603b3aff5e742cb8fa191b00372567e
- Tool call ID: call_c63e779ca55381d7c61b134a
- Command: ls -la ~/.hermes/cron/ 2>/dev/null | head -30; ls ~/.hermes/cache 2>/dev/null | head
- Exit code: 0, duration: 127ms, no error
- ~/.hermes/cron contains deliveries.db, executions.db, jobs.json, dispatch_held.json, email-inbox-triage.state.json, email-triage-state.json, email-triage-lastrun, inbox_triage_lastrun, catch_up_occurrences, admissions/ and external-workers/ dirs, multiple .fire lock files
- ~/.hermes/cache contains audio, banner_snapshot.json, blocked-scripts, browser-use, default-plugins.lock/rerun/settled, delegation, documents, endpoint_model_metadata.json

## Concepts
- directory listing
- cron jobs
- ~/.hermes/cron
- file system inspection

## Files
- `~/.hermes/cron/`
- `~/.hermes/cache/`

_Importance: 5 · Confidence: 1_
