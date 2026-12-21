---
type: CommandRun
title: Queried macOS Mail Envelope Index SQLite database
description: Ran terminal command to count messages per mailbox and total messages
resource: agentmemory://observation/obs_mx7g02jd_7153decc6b99
tags: ["SQLite", "macOS Mail Envelope Index", "mailbox query", "commandrun"]
timestamp: 2026-12-03T10:59:27.577134+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect the macOS Mail app's Envelope Index SQLite database. It retrieved per-mailbox message counts and a grand total of 56,822 messages across all mailboxes, completing successfully in 135ms.

## Facts
- Tool: terminal, duration: 135ms, status: ok
- Command queried ~/Library/Mail/V10/MailData/"Envelope Index" SQLite database
- First query grouped message counts by mailbox, returning 20 rows (mailbox IDs 3 through 52)
- Largest mailbox counts: mailbox 4 with 15978 messages, mailbox 42 with 6137 messages
- Second query returned total message count: 56822
- Exit code 0, no errors
- Task ID: cron:4146a8cc1cca:e5d518385bd1416c9f72e70b05f39d15

## Concepts
- SQLite
- macOS Mail Envelope Index
- mailbox query

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 4 · Confidence: 1_
