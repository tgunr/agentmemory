---
type: CommandRun
title: Checked macOS iCloud metadata for PDF file
description: Verified iCloud ubiquitous/download status attributes for ARRL Handbook 2018.pdf
resource: agentmemory://observation/obs_mxvsg8nx_e32b7d74026c
tags: ["macOS file metadata", "mdls", "iCloud Drive", "kMDItemIsUbiquitous", "commandrun"]
timestamp: 2026-12-20T11:54:25.627702+00:00
source: agentmemory
session_id: local-5dc4aa84aed0b7c8c160747b6bd8254024ea06278137ee6a6f3eda5ebcd81af2
importance: 2
confidence: 1
---
# Summary

Ran mdls on a local PDF file to inspect its iCloud synchronization metadata. All ubiquitous and download status attributes returned null, confirming the file resides locally and is not managed by iCloud Drive. This matters for understanding file availability and sync state in the user's Documents/Books directory.

## Facts
- Command used mdls to query kMDItemIsUbiquitous, kMDItemIsDownloaded, kMDItemDownloadingStatus
- Target file: /Users/davec/Documents/Books/ARRL Handbook 2018.pdf
- All three attributes returned (null), indicating file is not iCloud-synced
- Raw kMDItemIsUbiquitous also returned (null)
- Exit code was 0 with no error

## Concepts
- macOS file metadata
- mdls
- iCloud Drive
- kMDItemIsUbiquitous

## Files
- `/Users/davec/Documents/Books/ARRL Handbook 2018.pdf`

_Importance: 2 · Confidence: 1_
