---
type: FileRead
title: Read Mailbox Info.plist
description: Inspecting Apple Mail mailbox configuration
resource: agentmemory://observation/obs_mxocxiyv_ea3201825ef1
tags: ["Apple Mail mbox", "plist", "IMAP", "fileread"]
timestamp: 2026-12-15T07:05:35.047778+00:00
source: agentmemory
session_id: local-c563fe54e2b78f17df99e582da72a94a84d320ecd4a2e3626ab3816ef414c0c8
importance: 2
confidence: 1
---
# Summary

The system read the Info.plist file from a macOS Mail mbox directory to examine mailbox settings, including unread counts and sorting preferences.

## Facts
- MailboxName is INBOX
- MailboxID is F99C72AB-B788-4E90-B3E6-0ADC61A5902F
- IMAPMailboxUnseenCount is 5
- SortOrder is set to received-date in descending order

## Concepts
- Apple Mail mbox
- plist
- IMAP

## Files
- `/Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/INBOX.mbox/Info.plist`

_Importance: 2 · Confidence: 1_
