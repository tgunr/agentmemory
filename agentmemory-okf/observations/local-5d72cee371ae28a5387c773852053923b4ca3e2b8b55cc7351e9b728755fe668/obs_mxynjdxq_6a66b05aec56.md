---
type: CommandRun
title: Checked himalaya version and hermes cache/cron contents
description: Terminal command run as part of cron task
resource: agentmemory://observation/obs_mxynjdxq_6a66b05aec56
tags: ["himalaya email client", "hermes cron email triage", "macos aarch64", "email-inbox-triage", "commandrun"]
timestamp: 2026-12-22T12:00:12.878115+00:00
source: agentmemory
session_id: local-5d72cee371ae28a5387c773852053923b4ca3e2b8b55cc7351e9b728755fe668
importance: 5
confidence: 1
---
# Summary

A terminal command verified the himalaya email client installation and inspected the hermes cache scratch directory and cron directory. The output reveals an email triage infrastructure on macos with SQLite databases and state files for automated email processing.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- ~/.hermes/cache/scratch contains envidx.sqlite (~96MB), .last_prune, and other files
- ~/.hermes/cron contains: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage, email-inbox-triage.state.json, email-triage-lastrun, email-triage-state.json, executions.db, inbox_triage_lastrun
- Command completed successfully with exit code 0 in 955ms
- Task ID: cron:4146a8cc1cca:649f42cc5e2a4da5b25fbdb7e859b5d7

## Concepts
- himalaya email client
- hermes cron email triage
- macos aarch64
- email-inbox-triage

## Files
- `/opt/homebrew/bin/himalaya`
- `~/.hermes/cache/scratch`
- `~/.hermes/cron`

_Importance: 5 · Confidence: 1_
