---
type: file_write
title: Create mail verification script
description: Writing a Node.js script to query macOS Mail SQLite database
resource: agentmemory://observation/obs_mxof86rx_19824f8edf28
tags: ["SQLite", "macOS Mail Database", "node:sqlite", "Envelope Index", "file_write"]
timestamp: 2026-12-15T08:09:51.693867+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 3
confidence: 1
---
# Summary

A diagnostic script was created to inspect the macOS Mail 'Envelope Index' SQLite database. The script performs several queries to sample mailboxes and recent messages to verify data structure and unread counts.

## Facts
- Target database path: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Uses node:sqlite DatabaseSync in readOnly mode
- Queries mailboxes and messages for ROWID, unread counts, and recent message details
- File written to /tmp/hermes-verify-mail-recent.js

## Concepts
- SQLite
- macOS Mail Database
- node:sqlite
- Envelope Index

## Files
- `/tmp/hermes-verify-mail-recent.js`

_Importance: 3 · Confidence: 1_
