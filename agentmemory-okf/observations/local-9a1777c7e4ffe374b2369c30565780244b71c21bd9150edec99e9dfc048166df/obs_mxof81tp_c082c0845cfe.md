---
type: file_write
title: Create mail schema verification script
description: Writing a Node.js script to inspect macOS Mail SQLite database
resource: agentmemory://observation/obs_mxof81tp_c082c0845cfe
tags: ["SQLite schema inspection", "macOS Mail database", "node:sqlite", "Envelope Index", "file_write"]
timestamp: 2026-12-15T08:09:45.277816+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 4
confidence: 1
---
# Summary

A JavaScript utility was written to `/tmp/hermes-verify-mail-schema.js` to programmatically inspect the schema of the macOS Mail Envelope Index database. This is intended to verify table structures for future queries.

## Facts
- Script uses node:sqlite DatabaseSync for read-only access
- Target database path: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Script inspects column names for messages, mailboxes, senders, subjects, and addresses tables

## Concepts
- SQLite schema inspection
- macOS Mail database
- node:sqlite
- Envelope Index

## Files
- `/tmp/hermes-verify-mail-schema.js`

_Importance: 4 · Confidence: 1_
