---
type: CommandRun
title: Hermes cron email triage state files inspected
description: Terminal command read five state files under ~/.hermes/cron/
resource: agentmemory://observation/obs_mxwe3m3j_fefd7dccd700
tags: ["email triage", "cron state", "IMAP", "Hermes", "dispatch held", "commandrun"]
timestamp: 2026-12-20T22:00:28.063985+00:00
source: agentmemory
session_id: local-e9915fa34162e85a52e52abe5d93bc979740833b85b5ca47f7f3ed9e6ad69acb
importance: 3
confidence: 1
---
# Summary

A terminal command inspected Hermes email triage cron state files to verify automated email processing status. The files show multiple runs on 2026-12-20 across iCloud and Gmail accounts using himalaya IMAP v2.1.0, with zero messages qualifying for dispatch and all operations read-only. dispatch_held.json confirms no held items pending delivery.

## Facts
- Command cat'd ~/.hermes/cron/email-inbox-triage.state.json, email-triage-state.json, inbox_triage_lastrun, email-triage-lastrun, and dispatch_held.json
- email-inbox-triage.state.json: last_run_utc 2026-12-20T11:30:00Z, accounts default (davec@mac.com) and gmail (davec@carltontc.com), highest IDs 369776 and 114794, 0 qualified, read-only
- email-triage-state.json: last_run 2026-12-20T13:00:00-06:00, incremental IMAP mode via himalaya v2.1.0, highest IDs 369807 and 114809, 0 matches, nothing cleared the bar
- inbox_triage_lastrun contains 2026-12-20T10:00:00Z; email-triage-lastrun contains last_run_iso=2026-12-20T04:00:00-06:00
- dispatch_held.json: since and last both 1797439529.1993668, indicating no held dispatches
- All cron runs on 2026-12-20 were read-only; no manager/family mail, no reply-needed, no deadline mail qualified for dispatch

## Concepts
- email triage
- cron state
- IMAP
- Hermes
- dispatch held

## Files
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/cron/email-triage-state.json`
- `~/.hermes/cron/inbox_triage_lastrun`
- `~/.hermes/cron/email-triage-lastrun`
- `~/.hermes/cron/dispatch_held.json`

_Importance: 3 · Confidence: 1_
