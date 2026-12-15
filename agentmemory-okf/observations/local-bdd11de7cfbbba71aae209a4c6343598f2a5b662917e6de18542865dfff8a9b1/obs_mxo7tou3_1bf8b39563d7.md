---
type: Error
title: Command Timeout: sqlite3 on Envelope Index
description: Attempting to list tables in macOS Mail database
resource: agentmemory://observation/obs_mxo7tou3_1bf8b39563d7
tags: ["sqlite3 timeout", "macOS Mail database", "Envelope Index", "error"]
timestamp: 2026-12-15T04:42:37.947555+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 4
confidence: 1
---
# Summary

The attempt to query the macOS Mail Envelope Index database timed out after the 30s limit. This suggests the database is likely large or currently locked by another process, requiring a higher timeout value.

## Facts
- Command: /usr/bin/sqlite3 -readonly "/Users/davec/Library/Mail/V10/MailData/Envelope Index" ".tables"
- Exit code: 124 (Timeout)
- Timeout duration: 30 seconds

## Concepts
- sqlite3 timeout
- macOS Mail database
- Envelope Index

## Files
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`

_Importance: 4 · Confidence: 1_
