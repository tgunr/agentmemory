---
type: CommandRun
title: Queried macOS Mail Envelope Index SQLite schema
description: Inspected tables and messages table schema in ~/Library/Mail/V10/MailData/"Envelope Index"
resource: agentmemory://observation/obs_mx7fze83_7b95af59f3e6
tags: ["SQLite database schema", "macOS Mail Envelope Index", "correo electrónico macOS", "commandrun"]
timestamp: 2026-12-03T10:58:56.067615+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 4
confidence: 1
---
# Summary

Ran sqlite3 against the macOS Mail app's Envelope Index database to list available tables and inspect the messages table schema. This reveals the underlying structure Mail uses to store email metadata, which is relevant for understanding how messages are indexed and queried on the system.

## Facts
- Command executed: sqlite3 on "Envelope Index" with .tables and .schema messages
- Database contains tables: messages, conversations, addresses, attachments, senders, recipients, subjects, mailboxes, summaries, events, and many indexing_analytics tables
- messages table schema begins: ROWID INTEGER PRIMARY KEY AUTOINCREMENT, message_id, global_message_id, sender, subject, date_sent, date_received, mailbox, flags, read, flagged, deleted, size, conversation_id
- Command completed successfully with status ok and no error message

## Concepts
- SQLite database schema
- macOS Mail Envelope Index
- correo electrónico macOS

## Files
- `~/Library/Mail/V10/MailData/"Envelope Index"`

_Importance: 4 · Confidence: 1_
