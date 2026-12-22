---
type: CommandRun
title: Listed ~/.hermes/cron and searched for inbox references
description: Terminal command run as part of cron task investigation
resource: agentmemory://observation/obs_mxx974rj_a6c8fa1af0c6
tags: ["cron job directory", "email inbox triage", "lock files", "shell command execution", "commandrun"]
timestamp: 2026-12-21T12:31:00.319484+00:00
source: agentmemory
session_id: local-21ae4712d2a1c058a011b9d688af2771c4db4167ff14d5b84db677712c81cb0b
importance: 3
confidence: 1
---
# Summary

An exploratory terminal command listed the ~/.hermes/cron directory structure and searched for files containing "inbox". The output revealed an email-inbox-triage directory, an email-triage-state.json file, various job lock files, and several jobs.json backup files, suggesting this is a cron-based job scheduling system with email triage functionality.

## Facts
- Command: ls -la ~/.hermes/cron 2>/dev/null | head -30; echo "---"; grep -ril "inbox" ~/.hermes/cron 2>/dev/null | head -10
- Exit code 0, duration 264ms, no error
- Directory contains 44 entries owned by davec:staff
- Notable files: deliveries.db (102400 bytes), dispatch_held.json (63 bytes), email-inbox-triage.state.json (651 bytes), email-triage-state.json (887 bytes), email-triage-lastrun (90 bytes), catch_up_occurrences (3 bytes)
- Directories present: admissions, email-inbox-triage
- Lock files present: multiple .fire-*.lock files, .jobs.lock, .tick.lock
- Grep found "inbox" in email-triage-state.json, jobs.json.bak-*, and output/*.md files
- Task ID: cron:4146a8cc1cca:1ff6a0246cb3403694adf74942903a9a

## Concepts
- cron job directory
- email inbox triage
- lock files
- shell command execution

## Files
- `/Users/davec/.hermes/cron/`
- `/Users/davec/.hermes/cron/email-inbox-triage/`
- `/Users/davec/.hermes/cron/admissions/`
- `/Users/davec/.hermes/cron/deliveries.db`
- `/Users/davec/.hermes/cron/dispatch_held.json`
- `/Users/davec/.hermes/cron/email-inbox-triage.state.json`
- `/Users/davec/.hermes/cron/email-triage-lastrun`
- `/Users/davec/.hermes/cron/email-triage-state.json`
- `/Users/davec/.hermes/cron/jobs.json.bak-20261215-okfworkdir`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-kilo-models`
- `/Users/davec/.hermes/cron/jobs.json.bak-disable-mail`
- `/Users/davec/.hermes/cron/output/a9b330e497a5/`

_Importance: 3 · Confidence: 1_
