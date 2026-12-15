---
type: CommandRun
title: Verify Mail Schema via Node.js
description: Running hermes-verify-mail-schema.js to inspect SQLite columns
resource: agentmemory://observation/obs_mxof83o4_d6b53ac8ef35
tags: ["SQLite schema", "database schema verification", "mail database structure", "commandrun"]
timestamp: 2026-12-15T08:09:47.668187+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 5
confidence: 1
---
# Summary

A Node.js script was executed in the terminal to verify the SQLite schema for the mail system. The output provides the exact column names for messages, mailboxes, senders, addresses, and subjects, ensuring structural integrity for mail processing.

## Facts
- The messages table contains columns: ROWID, message_id, global_message_id, remote_id, document_id, sender, subject, summary, date_sent, date_received, mailbox, etc.
- The mailboxes table contains: ROWID, url, total_count, unread_count, deleted_count, unseen_count, change_identifier, source.
- The senders table contains: ROWID, contact_identifier, bucket, user_initiated.
- The addresses table contains: ROWID, address, comment.
- The subjects table contains: ROWID, subject.

## Concepts
- SQLite schema
- database schema verification
- mail database structure

## Files
- `/tmp/hermes-verify-mail-schema.js`

_Importance: 5 · Confidence: 1_
