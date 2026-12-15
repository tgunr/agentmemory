---
type: Error
title: File search failed: Path not found
description: Attempted to search for .emlx files in Gmail mbox directory
resource: agentmemory://observation/obs_mxobi77q_0248c2c763ec
tags: ["file system error", "mbox format", "emlx files", "path resolution", "error"]
timestamp: 2026-12-15T06:25:40.358001+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 3
confidence: 1
---
# Summary

An attempt to list or search for email files within a specific Mail/Gmail mbox directory failed because the specified path does not exist on the filesystem. This prevents the retrieval of message files for the current task.

## Facts
- The tool search_files failed with a "Path not found" error.
- Target path: /Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/[Gmail].mbox/INBOX.mbox
- Search pattern used: *.emlx

## Concepts
- file system error
- mbox format
- emlx files
- path resolution

## Files
- `/Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/[Gmail].mbox/INBOX.mbox`

_Importance: 3 · Confidence: 1_
