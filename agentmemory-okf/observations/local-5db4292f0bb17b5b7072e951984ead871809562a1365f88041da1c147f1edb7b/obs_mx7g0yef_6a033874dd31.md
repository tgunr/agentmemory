---
type: CommandRun
title: Queried Apple Mail Envelope Index SQLite database
description: Terminal command retrieved email date statistics and recent message subjects
resource: agentmemory://observation/obs_mx7g0yef_6a033874dd31
tags: ["SQLite database", "Apple Mail Envelope Index", "email metadata querying", "commandrun"]
timestamp: 2026-12-03T11:00:08.871051+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to inspect Apple Mail's local SQLite database, querying the Envelope Index for message date ranges and the five most recent emails in mailbox 3. The query succeeded, returning Unix timestamp statistics and recent email subjects including marketing, entertainment, and account alert messages.

## Facts
- Executed sqlite3 queries against ~/Library/Mail/V10/MailData/"Envelope Index" database
- Date statistics: min=1058230086, max=1796290737, avg=1616242118.49278
- Retrieved 5 most recent non-deleted messages from mailbox 3 ordered by date_received DESC
- Most recent email subject: "HARVEY GIFTING SEASON! Start Now!" (rowid 248576)
- Command completed successfully with exit_code 0 and no errors

## Concepts
- SQLite database
- Apple Mail Envelope Index
- email metadata querying

## Files
- `~/Library/Mail/V10/MailData/Envelope Index`

_Importance: 3 · Confidence: 1_
