---
type: CommandRun
title: Scan macOS Mail .emlx files for recent messages
description: Python script to parse email metadata from Mail V10 directories
resource: agentmemory://observation/obs_mtsqokk8_1b9012a9ba69
tags: ["macOS Mail .emlx parsing", "MIME decoding", "File system crawling", "Python email module", "commandrun"]
timestamp: 2026-09-08T14:02:47.186377+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_090026
importance: 3
confidence: 1
---
# Summary

The user executed a Python script to scan multiple macOS Mail V10 data directories for .emlx files modified after a specific timestamp. The script attempted to parse email subjects, dates, and senders, but no recent emails were found.

## Facts
- Targeted directories: /Users/davec/Library/Mail/V10/.../Data
- Filter: Only files modified after 2026-09-08T12:05:00+00:00
- File extension searched: .emlx
- Result: 0 hits found

## Concepts
- macOS Mail .emlx parsing
- MIME decoding
- File system crawling
- Python email module

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Data`
- `/Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/INBOX.mbox/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/Data`
- `/Users/davec/Library/Mail/V10/6F1256F1-4DF7-41AA-901B-1A04C8C6C129/INBOX.mbox/6F1256F1-4DF7-41AA-901B-1A04C8C6C129/Data`

_Importance: 3 · Confidence: 1_
