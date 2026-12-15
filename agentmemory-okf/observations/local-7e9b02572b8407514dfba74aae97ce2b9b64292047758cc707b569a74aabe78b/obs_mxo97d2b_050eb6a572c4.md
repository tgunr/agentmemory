---
type: file_write
title: Create SQLite inspection script for Mail.app
description: Writing /tmp/hermes-verify-mdsql.js to probe Envelope Index
resource: agentmemory://observation/obs_mxo97d2b_050eb6a572c4
tags: ["SQLite schema inspection", "macOS Mail.app Envelope Index", "node:sqlite", "Unix epoch conversion", "file_write"]
timestamp: 2026-12-15T05:21:15.491426+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 5
confidence: 1
---
# Summary

A diagnostic script was created to inspect the structure of the macOS Mail.app Envelope Index SQLite database. This will allow for schema discovery and data extraction from mailboxes, messages, and attachments.

## Facts
- Target database: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Uses node:sqlite (DatabaseSync) for read-only access
- Supports modes: 'schema' (table/column inspection), 'mailboxes' (listing mailboxes), and 'query' (testing epoch conversion)
- Includes logic to handle Apple's specific epoch offset (978307200)

## Concepts
- SQLite schema inspection
- macOS Mail.app Envelope Index
- node:sqlite
- Unix epoch conversion

## Files
- `/tmp/hermes-verify-mdsql.js`

_Importance: 5 · Confidence: 1_
