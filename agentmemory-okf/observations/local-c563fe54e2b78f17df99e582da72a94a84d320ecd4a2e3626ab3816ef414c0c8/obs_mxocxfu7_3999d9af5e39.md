---
type: CommandRun
title: List Apple Mail V10 directory structure
description: Exploration of ~/Library/Mail/V10/ contents
resource: agentmemory://observation/obs_mxocxfu7_3999d9af5e39
tags: ["macOS Mail storage structure", "mbox format", "SQLite Write-Ahead Logging (WAL)", "Apple Mail V10", "commandrun"]
timestamp: 2026-12-15T07:05:30.991135+00:00
source: agentmemory
session_id: local-c563fe54e2b78f17df99e582da72a94a84d320ecd4a2e3626ab3816ef414c0c8
importance: 3
confidence: 1
---
# Summary

The user executed a loop to list the contents of subdirectories within the macOS Mail V10 storage path. This was done to map out the mailbox structure and identify where index files and mbox data are stored.

## Facts
- The Mail storage directory contains multiple UUID-named subdirectories representing different accounts/stores.
- Mailboxes are stored as .mbox files within these subdirectories (e.g., INBOX.mbox, [Gmail].mbox).
- The MailData directory contains critical indexing files: Envelope Index, Envelope Index-wal, and Envelope Index-shm.
- Metadata and persistence files include various EMUbiquitouslyPersistedDictionary plists.

## Concepts
- macOS Mail storage structure
- mbox format
- SQLite Write-Ahead Logging (WAL)
- Apple Mail V10

## Files
- `~/Library/Mail/V10/`

_Importance: 3 · Confidence: 1_
