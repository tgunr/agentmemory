---
type: CommandRun
title: Queried macOS Mail Envelope Index SQLite database for specific messages
description: Terminal command run via terminal tool, status ok
resource: agentmemory://observation/obs_mx7g1xve_98f9936e5c60
tags: ["sqlite3", "macOS Mail database", "Unix timestamp conversion", "commandrun"]
timestamp: 2026-12-03T11:00:54.842857+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A terminal command queried the macOS Mail app's Envelope Index SQLite database for specific message rows and converted a Unix timestamp. Only one message (rowid 239948) matched the query, showing it as read in mailbox 3. The timestamp conversion shows the date is in November 2026.

## Facts
- Command queried sqlite3 database at ~/Library/Mail/V10/MailData/"Envelope Index" for messages rowid, mailbox, date_received, read where rowid IN (239036, 239094, 239101, 239102, 239948, 240309)
- Only rowid 239948 returned: mailbox=3, date_received=1793889854, read=1
- Timestamp 1793845454 converted to 2026-11-04 20:24:14 local and Thu Nov 5 02:24:14 UTC 2026
- Exit code 0, no error, duration 164ms

## Concepts
- sqlite3
- macOS Mail database
- Unix timestamp conversion

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 5 · Confidence: 1_
