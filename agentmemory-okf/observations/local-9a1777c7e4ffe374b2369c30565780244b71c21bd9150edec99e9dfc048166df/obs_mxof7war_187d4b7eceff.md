---
type: file_write
title: Create mail probe script
description: Writing a diagnostic script to inspect macOS Mail SQLite database
resource: agentmemory://observation/obs_mxof7war_187d4b7eceff
tags: ["SQLite", "macOS Mail Database", "node:sqlite", "Envelope Index", "file_write"]
timestamp: 2026-12-15T08:09:38.115646+00:00
source: agentmemory
session_id: local-9a1777c7e4ffe374b2369c30565780244b71c21bd9150edec99e9dfc048166df
importance: 4
confidence: 1
---
# Summary

A diagnostic JavaScript probe was written to /tmp/hermes-verify-mail-probe.js to inspect the macOS Mail Envelope Index database. This allows for verifying message counts, watermarks, and database integrity via SQLite queries.

## Facts
- Target database path: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Script uses node:sqlite DatabaseSync in readOnly mode
- Queries include table names, message counts, watermark checks, recent ROWIDs, and mailbox metadata

## Concepts
- SQLite
- macOS Mail Database
- node:sqlite
- Envelope Index

## Files
- `/tmp/hermes-verify-mail-probe.js`

_Importance: 4 · Confidence: 1_
