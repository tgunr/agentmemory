---
type: CommandRun
title: Remote directory structure discovery on pro.local
description: Investigating Document directories via SSH
resource: agentmemory://observation/obs_mub68cdk_7721f538a3e8
tags: ["SSH remote execution", "iCloud Drive path", "symbolic links", "macOS file system", "commandrun"]
timestamp: 2026-09-21T11:37:55.109100+00:00
source: agentmemory
session_id: 20260921_063601_6d3667
importance: 3
confidence: 1
---
# Summary

The agent ran remote commands via SSH to locate document-related directories on the 'pro.local' host. It confirmed the presence of both a local 'Documents' folder and a specific 'Documents' folder within the iCloud Drive path.

## Facts
- Home directory contains a 'Documents' folder.
- A symbolic link 'icloud' exists pointing to '~/Library/Mobile Documents/com~apple~CloudDocs'.
- iCloud Drive path contains its own 'Documents' directory.

## Concepts
- SSH remote execution
- iCloud Drive path
- symbolic links
- macOS file system

## Files
- `/Users/davec/Documents`
- `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/Documents`

_Importance: 3 · Confidence: 1_
