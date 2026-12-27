---
type: FileRead
title: Email triage cron state files inspected
description: Read three Hermes email-triage state files; last run 2026-12-23 14:00 CST
resource: agentmemory://observation/obs_my0nchzt_7c527f992802
tags: ["email triage cron", "Himalaya IMAP", "watermark-based scanning", "fileread"]
timestamp: 2026-12-23T21:30:23.897246+00:00
source: agentmemory
session_id: local-e73b1a14e49b74d34b77b14bc9c4114cefbb5860490d933e4962b17a8e51efa4
importance: 2
confidence: 1
---
# Summary

The terminal command read three email-triage state files to confirm cron health. The active cron last ran 2026-12-23 14:00 CST across both accounts, scanning 25 new messages but qualifying none (all 1/5 priority). A stale legacy state file for davec@polymicro.net remains from August 2026.

## Facts
- Active cron state file: ~/.hermes/cron/email-inbox-triage.state.json, last_run_utc 2026-12-23T20:00:00Z (14:00 CST)
- Accounts checked: default (davec@mac.com) and gmail (davec@carltontc.com)
- Watermarks: highest_id_seen_default 370098, highest_id_seen_gmail 114963
- 25 messages scanned since prior run; 0 qualified; all scored 1/5
- Scanned iCloud items (Kickstarter, TurboTax, USPS digest, VA prescription, Amazon delivery, etc.) and Gmail self-sent gateway copies; no manager/family mail, no reply-needed items
- Legacy state file ~/.hermes/email-triage-state.json: account davec@polymicro.net, last run 2026-08-29, baseline unread id 111628 (Bob Doyle/DiaCom)
- Lastrun marker ~/.hermes/email-triage-lastrun.txt: 2026-12-22T00:30:00-06:00
- Read-only run; no mutations performed

## Concepts
- email triage cron
- Himalaya IMAP
- watermark-based scanning

## Files
- `~/.hermes/cron/email-inbox-triage.state.json`
- `~/.hermes/email-triage-state.json`
- `~/.hermes/email-triage-lastrun.txt`

_Importance: 2 · Confidence: 1_
