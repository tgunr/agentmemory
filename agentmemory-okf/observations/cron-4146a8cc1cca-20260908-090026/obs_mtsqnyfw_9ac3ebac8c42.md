---
type: CommandRun
title: Locate Mailbox directories
description: Searching for mbox directories in macOS Mail library
resource: agentmemory://observation/obs_mtsqnyfw_9ac3ebac8c42
tags: ["macOS Mail storage", "mbox format", "file system discovery", "commandrun"]
timestamp: 2026-09-08T14:02:18.512922+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_090026
importance: 3
confidence: 1
---
# Summary

The system searched the macOS Mail V10 directory for INBOX.mbox folders to identify local mail storage locations. Multiple mailbox UUIDs were discovered, indicating multiple accounts or mail containers.

## Facts
- Executed find command on ~/Library/Mail/V10
- Found three INBOX.mbox directories
- Paths: /Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox, /Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/INBOX.mbox, /Users/davec/Library/Mail/V10/6F1256F1-4DF7-41AA-901B-1A04C8C6C129/INBOX.mbox

## Concepts
- macOS Mail storage
- mbox format
- file system discovery

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox`
- `~/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/INBOX.mbox`
- `~/Library/Mail/V10/6F1256F1-4DF7-41AA-901B-1A04C8C6C129/INBOX.mbox`

_Importance: 3 · Confidence: 1_
