---
type: file_write
title: Create Mail.app Envelope Index query script
description: Node.js script to extract and deduplicate email metadata from SQLite
resource: agentmemory://observation/obs_mxo9dky0_f3f7b15af60b
tags: ["SQLite database inspection", "macOS Mail.app Envelope Index", "data deduplication", "node:sqlite", "file_write"]
timestamp: 2026-12-15T05:26:05.640301+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 5
confidence: 1
---
# Summary

The user created a specialized Node.js script to inspect the local macOS Mail.app SQLite database. The script performs complex joins across messages, addresses, subjects, and mailboxes to extract a window of recent email activity for verification purposes.

## Facts
- Targets macOS Mail.app database at /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Uses node:sqlite for read-only access
- Queries messages received after 2026-12-03T10:55:00Z
- Filters out Junk, Spam, Deleted, Sent, Drafts, and Trash mailboxes
- Deduplicates messages using global_message_id or document_id
- Outputs results to /tmp/hermes-verify-window.json and /tmp/hermes-verify-window.txt

## Concepts
- SQLite database inspection
- macOS Mail.app Envelope Index
- data deduplication
- node:sqlite

## Files
- `/tmp/hermes-verify-mdsql.js`

_Importance: 5 · Confidence: 1_
