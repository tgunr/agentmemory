---
type: FileRead
title: Read Mailbox Info.plist
description: Inspecting Apple Mail mbox metadata
resource: agentmemory://observation/obs_mxoc9mbp_c003b3272e02
tags: ["Apple Mail mbox", "plist", "IMAP synchronization", "UIDNEXT/UIDVALIDITY", "fileread"]
timestamp: 2026-12-15T06:46:59.653280+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 3
confidence: 1
---
# Summary

The user read the Info.plist file from an Apple Mail mbox directory to examine mailbox configuration and sync metadata. This provides critical details about the inbox state, including UID values and last synchronization time.

## Facts
- MailboxName is INBOX
- MailboxID is 016FEE79-5940-4BDB-A942-2F798292E54F
- UIDNEXT is 368910 and UIDVALIDITY is 1209296721
- MailboxLastSyncDate is 2026-12-15T03:59:06Z

## Concepts
- Apple Mail mbox
- plist
- IMAP synchronization
- UIDNEXT/UIDVALIDITY

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/Info.plist`

_Importance: 3 · Confidence: 1_
