---
type: FileRead
title: Read Mailbox Info.plist
description: Examining macOS Mail mbox metadata
resource: agentmemory://observation/obs_mxo77pqn_ef634b21ba6b
tags: ["mbox", "plist", "IMAP synchronization", "UIDNEXT", "UIDVALIDITY", "fileread"]
timestamp: 2026-12-15T04:25:32.687989+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 3
confidence: 1
---
# Summary

The system read the Info.plist file for a specific macOS Mail INBOX mbox folder. This file contains critical IMAP synchronization metadata, including UID values and mailbox identifiers.

## Facts
- Mailbox Name: INBOX
- Mailbox ID: 016FEE79-5940-4BDB-A942-2F798292E54F
- UIDNEXT: 368910
- UIDVALIDITY: 1209296721
- Last Sync Date: 2026-12-15T03:59:06Z

## Concepts
- mbox
- plist
- IMAP synchronization
- UIDNEXT
- UIDVALIDITY

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/Info.plist`

_Importance: 3 · Confidence: 1_
