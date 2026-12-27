---
type: CommandRun
title: Inspected Apple Mail SQLite database and INBOX .emlx files
description: Terminal query against Envelope Index and directory listing of Messages folder
resource: agentmemory://observation/obs_mx7g1p5i_bf2700e426f0
tags: ["Apple Mail", "SQLite", "Envelope Index", ".emlx", "macOS Mail database", "commandrun"]
timestamp: 2026-12-03T11:00:43.542911+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

A terminal command queried the Apple Mail V10 Envelope Index SQLite database for recent non-deleted messages in mailbox 3, then listed .emlx message files in a specific INBOX subdirectory. The output confirms mail database access and shows message files stored on disk, relevant for understanding local email storage structure.

## Facts
- Ran sqlite3 on ~/Library/Mail/V10/MailData/"Envelope Index" querying messages where mailbox=3 AND deleted=0, ordered by date_received DESC LIMIT 3
- Query returned 3 rows: rowids 248576 (date_received 1796290737), 248574 (1796290694), 248572 (1796289695), all read=1, flagged=0
- Listed /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/3/2/Messages/
- Directory contains .emlx files: 239036.emlx, 239093.partial.emlx, 239094.emlx, 239101.emlx, 239102.emlx
- Command exited with code 0, no error

## Concepts
- Apple Mail
- SQLite
- Envelope Index
- .emlx
- macOS Mail database

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/9/3/2/Messages/`

_Importance: 4 · Confidence: 1_
