---
type: file_write
title: Create mail probe script
description: Writing a Node.js script to inspect macOS Mail SQLite database
resource: agentmemory://observation/obs_mxoe5vjr_9c16d7432e8c
tags: ["SQLite schema inspection", "macOS Mail Envelope Index", "node:sqlite", "DatabaseSync", "file_write"]
timestamp: 2026-12-15T07:40:04.215701+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 4
confidence: 1
---
# Summary

A diagnostic script was written to explore the schema and contents of the macOS Mail Envelope Index. It aims to extract metadata like sender addresses, subjects, and mailbox URLs for recent messages.

## Facts
- Target database: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Uses node:sqlite DatabaseSync for synchronous access
- Script attempts to join messages, mailboxes, senders, and subjects tables
- Includes fallback query if JOIN fails
- Filters for recent messages (ROWID >= 252880)

## Concepts
- SQLite schema inspection
- macOS Mail Envelope Index
- node:sqlite
- DatabaseSync

## Files
- `/tmp/hermes-mailprobe2-20261215-0130.mjs`

_Importance: 4 · Confidence: 1_
