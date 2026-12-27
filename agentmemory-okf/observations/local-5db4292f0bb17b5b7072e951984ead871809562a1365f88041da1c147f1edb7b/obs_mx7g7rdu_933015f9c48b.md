---
type: CommandRun
title: Queried macOS Mail Envelope Index SQLite database for specific senders/subjects
description: Python script via terminal searched emails by sender domain and subject
resource: agentmemory://observation/obs_mx7g7rdu_933015f9c48b
tags: ["SQLite database query", "macOS Mail Envelope Index", "email archiving and search", "commandrun"]
timestamp: 2026-12-03T11:05:26.370905+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A Python script queried the macOS Mail Envelope Index SQLite database to retrieve non-deleted emails from specific senders (caribsurf.com, vtext.com, dirt61dog@yahoo.com) or with "Bowling schedule" in the subject. The command succeeded, returning matching message rows with dates, read status, conversation IDs, senders, and subjects.

## Facts
- Tool: terminal, command: python3 querying SQLite at /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Database tables: messages, sender_addresses, addresses, subjects
- Filters: deleted=0, date_received>1789277483, mailbox IN (3,4,102)
- Sender patterns matched: %vtext.com, %david.chesnut%, %dirt61dog@yahoo%, %caribsurf.com%
- Subject pattern matched: %Bowling schedule%
- Results included emails from support@caribsurf.com, 5309904390@VTEXT.COM, dirt61dog@yahoo.com, and None sender
- Status: ok, exit_code 0, duration 161ms

## Concepts
- SQLite database query
- macOS Mail Envelope Index
- email archiving and search

## Files
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`

_Importance: 5 · Confidence: 1_
