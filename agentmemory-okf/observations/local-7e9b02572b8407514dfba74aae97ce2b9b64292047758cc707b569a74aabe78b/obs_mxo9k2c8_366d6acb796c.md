---
type: FileRead
title: Directory Listing: macOS Mail V10 Folder
description: Inspecting Mail application data directory
resource: agentmemory://observation/obs_mxo9k2c8_366d6acb796c
tags: ["macOS Mail storage", ".mbox format", "file system directory listing", "fileread"]
timestamp: 2026-12-15T05:31:08.120397+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 2
confidence: 1
---
# Summary

The tool read the contents of a specific Mail V10 storage directory. This provided a map of available .mbox mailboxes and metadata files within the user's local mail storage.

## Facts
- Path: /Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54
- Contains 22 entries: 21 directories (.mbox) and 1 file (.mboxCache.plist)
- Notable mailboxes include INBOX.mbox, [Gmail].mbox, Arrive - Shipments.mbox, and Guardio - Malicious.mbox
- The directory structure follows the macOS Mail storage format

## Concepts
- macOS Mail storage
- .mbox format
- file system directory listing

## Files
- `/Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54`

_Importance: 2 · Confidence: 1_
