---
type: CommandRun
title: Himalaya version check and hermes cron directory listing
description: Terminal command execution verifying email client and cron automation files
resource: agentmemory://observation/obs_mxvod9si_59b26557c90e
tags: ["himalaya email client", "cron automation", "email triage", "macOS", "commandrun"]
timestamp: 2026-12-20T10:00:08.657233+00:00
source: agentmemory
session_id: local-122d39125814ea73d7852678eafd6a1fc9053034919f2f3febf56106536660b2
importance: 3
confidence: 1
---
# Summary

The terminal command verified the himalaya email client installation and inspected the ~/.hermes/cron directory. The output reveals an email triage automation setup with state databases (deliveries.db, executions.db), triage scripts (email-inbox-triage), and state tracking files, indicating configured email automation on macOS.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64
- Date: Sun Dec 20 04:00:08 CST 2026
- ~/.hermes/cron contains email triage files: admissions, catch_up_occurrences, deliveries.db, dispatch_held.json, email-inbox-triage, email-inbox-triage.state.json, email-triage-lastrun, email-triage-state.json, executions.db, inbox_triage_lastrun
- Exit code: 0, no errors

## Concepts
- himalaya email client
- cron automation
- email triage
- macOS

## Files
- `/opt/homebrew/bin/himalaya`
- `~/.hermes/cron`

_Importance: 3 · Confidence: 1_
