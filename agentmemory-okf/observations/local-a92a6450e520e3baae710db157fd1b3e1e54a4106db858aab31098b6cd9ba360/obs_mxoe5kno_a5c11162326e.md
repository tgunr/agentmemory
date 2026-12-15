---
type: file_write
title: Create Mail Data Probe Script
description: Writing a diagnostic script to inspect Apple Mail SQLite database
resource: agentmemory://observation/obs_mxoe5kno_a5c11162326e
tags: ["SQLite inspection", "Apple epoch", "Database schema discovery", "Mail Envelope Index", "file_write"]
timestamp: 2026-12-15T07:39:50.100771+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 5
confidence: 1
---
# Summary

A diagnostic MJS script was written to `/tmp/hermes-mailprobe-20261215-0130.mjs` to inspect the structure and contents of the macOS Mail Envelope Index. The script is designed to validate schema, message counts, and date-based watermarks.

## Facts
- Script targets '/Users/davec/Library/Mail/V10/MailData/Envelope Index'
- Uses 'node:sqlite' DatabaseSync for read-only access
- Probes tables matching 'message' or 'mailbox' patterns
- Includes logic to compare Apple epoch vs Unix epoch for 'date_received'
- Attempts to extract recent messages via both ROWID and date_received ordering

## Concepts
- SQLite inspection
- Apple epoch
- Database schema discovery
- Mail Envelope Index

## Files
- `/tmp/hermes-mailprobe-20261215-0130.mjs`

_Importance: 5 · Confidence: 1_
