---
type: CommandRun
title: Disk usage check for CloudStorage and Mobile Documents
description: Running du command in the background
resource: agentmemory://observation/obs_mxohwlff_836518b0577e
tags: ["disk usage", "macOS file system", "iCloud storage", "du command", "commandrun"]
timestamp: 2026-12-15T09:24:49.659998+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

The agent initiated a background terminal command to calculate the disk usage of iCloud-related directories. This is likely being done to assess storage consumption or identify large files in cloud-synced folders.

## Facts
- Command executed: du -sh ~/Library/CloudStorage ~/Library/'Mobile Documents' 2>/dev/null; echo DONE-cloud
- Process running in background with PID 73488
- Notification is enabled upon completion

## Concepts
- disk usage
- macOS file system
- iCloud storage
- du command

## Files
- `~/Library/CloudStorage`
- `~/Library/Mobile Documents`

_Importance: 3 · Confidence: 1_
