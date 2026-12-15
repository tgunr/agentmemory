---
type: CommandRun
title: Inspect iCloud Drive directory structure via SSH
description: Investigating file paths and special characters in CloudDocs
resource: agentmemory://observation/obs_mub6djjq_8d65628342cf
tags: ["iCloud Drive path", "SSH remote execution", "macOS CloudDocs structure", "filesystem path inspection", "commandrun"]
timestamp: 2026-09-21T11:41:57.684424+00:00
source: agentmemory
session_id: 20260921_063601_6d3667
importance: 4
confidence: 1
---
# Summary

The user executed a remote SSH command to inspect the exact structure and naming of the iCloud Drive (CloudDocs) directory. This was done to resolve potential issues with special characters or hidden naming discrepancies in directories like 'Documents 2'.

## Facts
- CloudDocs root identified as "$HOME/Library/Mobile Documents/com~apple~CloudDocs/"
- Observed directory "Documents" and potential "Documents 2" via grep/stat command intent
- Directory listing shows various folders like 'Desktop', 'Documents', 'Projects', and 'Technical'
- Remote host 'pro.local' (192.168.88.7) accessed via SSH

## Concepts
- iCloud Drive path
- SSH remote execution
- macOS CloudDocs structure
- filesystem path inspection

## Files
- `~/Library/Mobile Documents/com~apple~CloudDocs/`

_Importance: 4 · Confidence: 1_
