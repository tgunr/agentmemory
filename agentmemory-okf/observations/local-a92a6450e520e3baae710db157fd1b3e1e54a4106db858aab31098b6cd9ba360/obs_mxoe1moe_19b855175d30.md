---
type: FileRead
title: List Apple Mail Data Directory
description: Exploring /Users/davec/Library/Mail/V10/MailData
resource: agentmemory://observation/obs_mxoe1moe_19b855175d30
tags: ["macOS Mail data structure", "SQLite WAL mode", "Apple property lists (.plist)", "fileread"]
timestamp: 2026-12-15T07:36:46.094045+00:00
source: agentmemory
session_id: local-a92a6450e520e3baae710db157fd1b3e1e54a4106db858aab31098b6cd9ba360
importance: 3
confidence: 1
---
# Summary

The agent read the contents of the macOS Mail V10 MailData directory to identify key data files. This provides a map of where message indexes, rules, and account metadata are stored.

## Facts
- The directory contains 29 entries: 5 directories and 24 files.
- The primary database file is 'Envelope Index' (approx. 96.6 MB).
- SQLite write-ahead logging (WAL) files are present: 'Envelope Index-wal' and 'ExternalUpdates.storedata-wal'.
- Various property lists (.plist) exist for mailbox categories, VIPs, rules, and recent searches.

## Concepts
- macOS Mail data structure
- SQLite WAL mode
- Apple property lists (.plist)

## Files
- `/Users/davec/Library/Mail/V10/MailData`

_Importance: 3 · Confidence: 1_
