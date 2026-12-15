---
type: file_write
title: Write Node.js probe for SQLite Mail Database
description: Creating a diagnostic script to query Apple Mail's Envelope Index
resource: agentmemory://observation/obs_mxoc9xqs_871d04d488e5
tags: ["SQLite", "node:sqlite", "Envelope Index", "database probing", "file_write"]
timestamp: 2026-12-15T06:47:14.452035+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 5
confidence: 1
---
# Summary

A diagnostic Node.js script was written to verify data retrieval from the local Mail SQLite database. It joins messages with addresses, subjects, summaries, and mailboxes to inspect recent mail activity.

## Facts
- The script targets the macOS Mail 'Envelope Index' SQLite database.
- It uses the `node:sqlite` DatabaseSync API for read-only access.
- The script performs two queries: one based on a date watermark and one retrieving the latest 40 messages by ROWID.
- Logs are written to /tmp/hermes-verify-nodeprobe3.txt.

## Concepts
- SQLite
- node:sqlite
- Envelope Index
- database probing

## Files
- `/tmp/hermes-verify-nodeprobe3.js`
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`

_Importance: 5 · Confidence: 1_
