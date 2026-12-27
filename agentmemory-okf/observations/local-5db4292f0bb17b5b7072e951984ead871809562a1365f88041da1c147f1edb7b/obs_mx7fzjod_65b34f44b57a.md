---
type: CommandRun
title: macOS Mail Envelope Index mailboxes schema inspection
description: sqlite3 query against ~/Library/Mail/V10/MailData/"Envelope Index"
resource: agentmemory://observation/obs_mx7fzjod_65b34f44b57a
tags: ["SQLite schema inspection", "macOS Mail Envelope Index database", "mailboxes table columns", "commandrun"]
timestamp: 2026-12-03T10:59:03.133990+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

Attempted to inspect the mailboxes table in Apple Mail's Envelope Index SQLite database to locate the INBOX mailbox by name, account, and path. The schema revealed the table does not contain name, account, or path columns—only url, counts, and change identifiers—so the SELECT queries failed. This matters because any automation relying on those columns to find mailboxes will not work against this schema.

## Facts
- Database path: ~/Library/Mail/V10/MailData/"Envelope Index"
- mailboxes table schema: ROWID, url, total_count, unread_count, deleted_count, unseen_count, unread_count_adjusted_for_duplicates, change_identifier, source, alleged_change_identifier; UNIQUE(url)
- Index mailboxes_source_index exists on mailboxes(source)
- Queries referencing columns name, account, path failed with "no such column: name" errors
- No row for INBOX could be retrieved because the expected columns do not exist in this table
- Command exit code was 0 despite SQL errors; both SELECT statements produced errors

## Concepts
- SQLite schema inspection
- macOS Mail Envelope Index database
- mailboxes table columns

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 5 · Confidence: 1_
