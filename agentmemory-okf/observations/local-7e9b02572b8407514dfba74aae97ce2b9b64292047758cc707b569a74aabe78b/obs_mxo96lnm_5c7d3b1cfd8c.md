---
type: FileRead
title: List MailData directory contents
description: Inspecting Apple Mail V10 data structure
resource: agentmemory://observation/obs_mxo96lnm_5c7d3b1cfd8c
tags: ["macOS Mail data structure", "SQLite WAL mode", "Apple Mail Envelope Index", "fileread"]
timestamp: 2026-12-15T05:20:39.970153+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 3
confidence: 1
---
# Summary

The user read the contents of the macOS Mail V10 MailData directory to understand the file structure. This is likely a precursor to investigating email databases or configuration files like the Envelope Index.

## Facts
- Directory /Users/davec/Library/Mail/V10/MailData contains 29 entries.
- The 'Envelope Index' is a large file (96,604,160 bytes) likely containing the main database.
- SQLite WAL and SHM files are present for 'Envelope Index' and 'ExternalUpdates.storedata'.
- Various .plist files exist for rules, VIPs, smart mailboxes, and dictionaries.

## Concepts
- macOS Mail data structure
- SQLite WAL mode
- Apple Mail Envelope Index

## Files
- `/Users/davec/Library/Mail/V10/MailData`

_Importance: 3 · Confidence: 1_
