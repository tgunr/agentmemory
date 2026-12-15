---
type: FileRead
title: Read Mail.app SQLite verification script
description: Inspecting /tmp/hermes-verify-mdsql.js
resource: agentmemory://observation/obs_mxo9dgtc_09233417be47
tags: ["SQLite", "macOS Mail.app Envelope Index", "node:sqlite", "data deduplication", "fileread"]
timestamp: 2026-12-15T05:26:00.288636+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 5
confidence: 1
---
# Summary

The agent read a utility script designed to interface with the macOS Mail.app SQLite database. This script is used to verify the schema and extract message metadata while filtering out system and junk mailboxes.

## Facts
- The script queries the macOS Mail.app 'Envelope Index' using node:sqlite.
- Database path: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- The script supports three modes: 'schema', 'mailboxes', and 'query'.
- The 'query' mode performs complex joins across messages, addresses, subjects, summaries, and mailboxes.
- Filtering logic excludes Junk, Spam, Deleted, Sent, Drafts, and Trash mailboxes.
- Deduplication logic in 'query' mode uses global_message_id or document_id, prioritizing INBOX entries.

## Concepts
- SQLite
- macOS Mail.app Envelope Index
- node:sqlite
- data deduplication

## Files
- `/tmp/hermes-verify-mdsql.js`

_Importance: 5 · Confidence: 1_
