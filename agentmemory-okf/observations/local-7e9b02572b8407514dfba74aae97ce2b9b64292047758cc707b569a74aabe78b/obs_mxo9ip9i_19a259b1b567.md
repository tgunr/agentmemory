---
type: FileRead
title: List Mailbox Directories
description: Exploring Apple Mail V10 directory structure
resource: agentmemory://observation/obs_mxo9ip9i_19a259b1b567
tags: ["Apple Mail directory structure", ".mbox format", "macOS Mail storage", "fileread"]
timestamp: 2026-12-15T05:30:04.518849+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 2
confidence: 1
---
# Summary

The agent read the contents of an Apple Mail V10 data directory to map out available mailboxes. This allows for targeted exploration of specific email folders such as INBOX or Archive.

## Facts
- Path: /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F
- Contains 46 entries: 45 .mbox directories and 1 .plist file
- Key mailboxes identified include INBOX.mbox, Sent Messages.mbox, Junk.mbox, and Archive.mbox
- Found a .mboxCache.plist file (size 23515)

## Concepts
- Apple Mail directory structure
- .mbox format
- macOS Mail storage

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F`

_Importance: 2 · Confidence: 1_
