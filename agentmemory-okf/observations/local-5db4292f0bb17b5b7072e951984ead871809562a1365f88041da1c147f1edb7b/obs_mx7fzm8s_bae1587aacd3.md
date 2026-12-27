---
type: CommandRun
title: Query Apple Mail inbox counts from Envelope Index
description: sqlite3 on ~/Library/Mail/V10/MailData/Envelope Index
resource: agentmemory://observation/obs_mx7fzm8s_bae1587aacd3
tags: ["Apple Mail", "SQLite", "Envelope Index", "IMAP", "commandrun"]
timestamp: 2026-12-03T10:59:06.460071+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

Queried the local Apple Mail SQLite Envelope Index for mailbox rows whose URL contains INBOX. Returned three IMAP inbox accounts with their unread and total message counts.

## Facts
- Rowid 1 inbox imap://93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/INBOX has 131 unread of 133 total
- Rowid 3 inbox imap://C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX has 0 unread of 1064 total
- Rowid 103 inbox imap://5C7C2487-79E5-4187-8B9E-45F2474ACD4A/INBOX has 0 unread of 3052 total
- Command completed successfully in 75 ms

## Concepts
- Apple Mail
- SQLite
- Envelope Index
- IMAP

## Files
- `~/Library/Mail/V10/MailData/Envelope Index`

_Importance: 3 · Confidence: 1_
