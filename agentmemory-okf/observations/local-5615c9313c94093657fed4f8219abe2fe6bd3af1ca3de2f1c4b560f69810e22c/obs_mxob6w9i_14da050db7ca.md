---
type: Error
title: Failed to read Envelope Index file
description: Attempted to read a large binary SQLite database as text
resource: agentmemory://observation/obs_mxob6w9i_14da050db7ca
tags: ["SQLite database", "Binary file handling", "Apple Mail data structure", "error"]
timestamp: 2026-12-15T06:16:52.950856+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 3
confidence: 1
---
# Summary

An attempt was made to read the Apple Mail Envelope Index file using a text-based file reader. The operation failed because the file is a large binary SQLite database, which is incompatible with standard text reading tools.

## Facts
- File path: /Users/davec/Library/Mail/V10/MailData/Envelope Index
- File type: SQLite database
- File size: 92.1 MB
- Error: Cannot display binary file as text

## Concepts
- SQLite database
- Binary file handling
- Apple Mail data structure

## Files
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`

_Importance: 3 · Confidence: 1_
