---
type: CommandRun
title: Queried Apple Mail Envelope Index database via sqlite3
description: Inspected mailboxes rowid 63-120 and message counts for mailboxes 1, 3, 103
resource: agentmemory://observation/obs_mx7g0jle_1b90befc62c9
tags: ["sqlite3", "Apple Mail Envelope Index", "macOS Mail database inspection", "email mailbox enumeration", "commandrun"]
timestamp: 2026-12-03T10:59:49.682915+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the macOS Apple Mail Envelope Index SQLite database, enumerating mailbox IMAP/local URLs for rowids 63 through 120 and aggregating message/deleted counts for mailboxes 1, 3, and 103. The output reveals multiple email accounts including Gmail (5C7C2487) and local folders, and confirms mailbox 3 contains 1064 messages with none deleted. This matters as reconnaissance of the local mail store structure and message volume.

## Facts
- Tool: terminal, command ran sqlite3 against ~/Library/Mail/V10/MailData/"Envelope Index"
- Listed mailbox URLs for rowids 63-120 across IMAP accounts (UUIDs C6E3F5E0, 93D09F21, 5C7C2487) and local accounts (UUIDs BD92AC14, 30012714)
- Converted 2026-09-13T05:31:23Z to epoch seconds: 1789277483
- Message group query result: "3|1064|0" — mailbox 3 has 1064 messages, 0 deleted
- Command completed successfully: exit_code 0, duration 102 ms, no error

## Concepts
- sqlite3
- Apple Mail Envelope Index
- macOS Mail database inspection
- email mailbox enumeration

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 5 · Confidence: 1_
