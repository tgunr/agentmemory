---
type: CommandRun
title: Queried macOS Mail Envelope Index SQLite schema
description: terminal command inspected addresses, senders, sender_addresses, subjects, recipients tables
resource: agentmemory://observation/obs_mx7fzspg_f31da01eed4f
tags: ["SQLite database schema", "macOS Mail Envelope Index", "email metadata database", "commandrun"]
timestamp: 2026-12-03T10:59:14.836985+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the schema of macOS Mail's Envelope Index SQLite database, retrieving table definitions for addresses, senders, sender_addresses, subjects, and recipients. The query succeeded, revealing how email metadata (addresses, senders, subjects, recipients) is structured and indexed in the Mail app's local database.

## Facts
- Command: sqlite3 ~/Library/Mail/V10/MailData/"Envelope Index" .schema addresses .schema senders .schema sender_addresses .schema subjects .schema recipients
- Status: ok, exit_code: 0, duration_ms: 95
- addresses table: ROWID, address TEXT COLLATE NOCASE, comment TEXT COLLATE BINARY, UNIQUE(address, comment)
- senders table: ROWID, contact_identifier, bucket INTEGER DEFAULT 0, user_initiated INTEGER DEFAULT 1, UNIQUE(contact_identifier)
- sender_addresses table: address INTEGER PRIMARY KEY, sender INTEGER REFERENCES senders(ROWID) ON DELETE CASCADE
- subjects table: ROWID, subject TEXT COLLATE RTRIM, UNIQUE(subject)
- recipients table: ROWID, message INTEGER, address INTEGER, type INTEGER, position INTEGER, UNIQUE(message, type, position)

## Concepts
- SQLite database schema
- macOS Mail Envelope Index
- email metadata database

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 5 · Confidence: 1_
