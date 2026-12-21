---
type: CommandRun
title: Query Apple Mail Envelope Index SQLite database
description: Terminal command listing mailboxes, unread counts, and total message counts
resource: agentmemory://observation/obs_mx7g08kv_0ea955f4bd41
tags: ["SQLite database query", "Apple Mail Envelope Index", "IMAP mailbox enumeration", "commandrun"]
timestamp: 2026-12-03T10:59:35.407147+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

A read-only SQLite query was executed against Apple Mail's Envelope Index database to enumerate configured mailboxes and their message counts. The command succeeded in 83ms and returned 56 rows before being truncated, revealing IMAP account structures, folder hierarchies, and unread message counts across multiple email accounts.

## Facts
- Command: sqlite3 ~/Library/Mail/V10/MailData/"Envelope Index" "SELECT rowid, url, unread_count, total_count FROM mailboxes ORDER BY rowid;" 2&>1 | head -60
- Tool: terminal, status: ok, duration: 83ms, is_error: false, error_message: null
- Database contains two IMAP accounts (UUIDs 93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54 and C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F) and one local SendLater account
- First IMAP account INBOX has 131 unread / 133 total; [Gmail]/All Mail has 307 unread / 15978 total
- Second IMAP account DIY folder has 324 unread / 370 total; Recipes has 15 unread / 416 total
- Output truncated after row 56 due to head -60 limit

## Concepts
- SQLite database query
- Apple Mail Envelope Index
- IMAP mailbox enumeration

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 3 · Confidence: 1_
