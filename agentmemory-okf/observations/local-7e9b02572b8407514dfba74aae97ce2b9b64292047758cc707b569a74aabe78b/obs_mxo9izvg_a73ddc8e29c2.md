---
type: CommandRun
title: List Mailbox Data Directory
description: Exploring contents of a specific Mail inbox subfolder
resource: agentmemory://observation/obs_mxo9izvg_a73ddc8e29c2
tags: ["mbox format", "macOS Mail directory structure", "file system enumeration", "commandrun"]
timestamp: 2026-12-15T05:30:18.268762+00:00
source: agentmemory
session_id: local-7e9b02572b8407514dfba74aae97ce2b9b64292047758cc707b569a74aabe78b
importance: 3
confidence: 0.9
---
# Summary

The user ran a terminal command to inspect the structure of a local macOS Mail directory. This reveals a standard mbox data layout with segmented message and attachment storage.

## Facts
- Command executed: ls "/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data" | head -n 30
- Directory contains numeric subdirectories (0-9), 'Attachments', and 'Messages'

## Concepts
- mbox format
- macOS Mail directory structure
- file system enumeration

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data`

_Importance: 3 · Confidence: 0.9_
