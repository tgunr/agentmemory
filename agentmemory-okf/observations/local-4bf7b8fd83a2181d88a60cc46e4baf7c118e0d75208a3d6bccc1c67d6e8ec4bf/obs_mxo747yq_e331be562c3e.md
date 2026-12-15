---
type: FileRead
title: List contents of macOS MailData directory
description: Exploring Apple Mail metadata and index files
resource: agentmemory://observation/obs_mxo747yq_e331be562c3e
tags: ["macOS Mail storage", "SQLite WAL mode", "Envelope Index", "plist files", "fileread"]
timestamp: 2026-12-15T04:22:49.682914+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 3
confidence: 1
---
# Summary

The user read the contents of the MailData directory to understand the structure of the macOS Mail storage. This reveals the presence of the Envelope Index and several SQLite-related files, which are critical for mail indexing and database operations.

## Facts
- Directory path: /Users/davec/Library/Mail/V10/MailData
- Contains 29 entries (5 directories, 24 files)
- Large file 'Envelope Index' found (approx. 96.6 MB)
- Presence of SQLite WAL and SHM files: Envelope Index-shm/wal, ExternalUpdates.storedata-shm/wal
- Various plist files for rules, VIPs, and smart mailboxes are present

## Concepts
- macOS Mail storage
- SQLite WAL mode
- Envelope Index
- plist files

## Files
- `/Users/davec/Library/Mail/V10/MailData`

_Importance: 3 · Confidence: 1_
