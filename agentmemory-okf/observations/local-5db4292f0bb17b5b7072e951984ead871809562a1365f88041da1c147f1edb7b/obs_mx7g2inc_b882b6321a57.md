---
type: file_write
title: Write Python script to dump Apple Mail messages from SQLite
description: Wrote /private/tmp/hermes-verify-triage-dump.py for mail triage verification
resource: agentmemory://observation/obs_mx7g2inc_b882b6321a57
tags: ["Apple Mail SQLite", "Envelope Index", "mail triage", "JSON export", "file_write"]
timestamp: 2026-12-03T11:01:21.768214+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

Wrote a Python verification script that reads Apple Mail's SQLite Envelope Index database and exports non-deleted messages from three mailboxes received after September 13, 2026 as JSON. The script extracts sender, subject, read/flagged status, and conversation IDs for triage review. The file was written and verified successfully.

## Facts
- Tool: write_file; path: /tmp/hermes-verify-triage-dump.py (resolved: /private/tmp/hermes-verify-triage-dump.py)
- Bytes written: 1246; status: ok; lint: ok; no errors
- Script queries Apple Mail Envelope Index SQLite DB at /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Date threshold: 1789277483 (2026-09-13T05:31:23Z); mailboxes: 3 (mac.com-INBOX), 4 (polymicro?-AllMail), 102 (unknown-AllMail)
- Output: JSON with count, mailboxes, and items containing rowid, received ISO timestamp, read/flagged status, conversation ID, sender, subject
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15; turn local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b

## Concepts
- Apple Mail SQLite
- Envelope Index
- mail triage
- JSON export

## Files
- `/private/tmp/hermes-verify-triage-dump.py`

_Importance: 5 · Confidence: 1_
