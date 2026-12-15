---
type: file_write
title: Create Node.js probe for SQLite Mail Envelope Index
description: Writing a diagnostic script to query macOS Mail database
resource: agentmemory://observation/obs_mxoc9bii_4e078ac8fa28
tags: ["SQLite", "node:sqlite", "DatabaseSync", "macOS Mail database", "Envelope Index", "file_write"]
timestamp: 2026-12-15T06:46:45.642583+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 4
confidence: 1
---
# Summary

The user created a Node.js script to verify connectivity and data retrieval from the macOS Mail Envelope Index SQLite database. The script uses a read-only connection and sets a busy_timeout to handle potential database locks.

## Facts
- Target database path: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Uses node:sqlite DatabaseSync for synchronous queries
- Queries messages with ROWID >= 252900 joined with addresses, subjects, and mailboxes
- Writes execution logs to /tmp/hermes-verify-nodeprobe2.txt

## Concepts
- SQLite
- node:sqlite
- DatabaseSync
- macOS Mail database
- Envelope Index

## Files
- `/tmp/hermes-verify-nodeprobe2.js`

_Importance: 4 · Confidence: 1_
