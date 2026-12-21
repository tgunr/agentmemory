---
type: CommandRun
title: Queried Apple Mail Envelope Index SQLite database for message counts
description: Terminal command calculating Apple epoch threshold and counting messages in mailboxes 3, 4, 102
resource: agentmemory://observation/obs_mx7g0rg1_90e4dcaa3f2c
tags: ["SQLite database query", "Apple Mail Envelope Index", "IMAP Gmail All Mail", "Apple Mail epoch timestamp", "commandrun"]
timestamp: 2026-12-03T10:59:59.857780+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A terminal command computed an Apple Mail epoch timestamp threshold and queried the Envelope Index SQLite database to count non-deleted messages received after that date in mailboxes 3, 4, and 102, then looked up mailbox 102's IMAP URL. The results show significant message volumes across the mailboxes and identify mailbox 102 as a Gmail All Mail folder.

## Facts
- Calculated Apple Mail epoch threshold: 810970283
- Mailbox 3: 1064 messages, mailbox 4: 15978 messages, mailbox 102: 3561 messages received after threshold
- Mailbox 102 identified as Gmail All Mail: imap://5C7C2487-79E5-4187-8B9E-45F2474ACD4A/%5BGmail%5D/All%20Mail
- Database path: ~/Library/Mail/V10/MailData/"Envelope Index"
- Command exit code: 0, no errors

## Concepts
- SQLite database query
- Apple Mail Envelope Index
- IMAP Gmail All Mail
- Apple Mail epoch timestamp

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 5 · Confidence: 1_
