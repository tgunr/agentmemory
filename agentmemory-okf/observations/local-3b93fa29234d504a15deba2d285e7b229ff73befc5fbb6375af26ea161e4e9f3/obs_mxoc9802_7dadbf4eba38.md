---
type: CommandRun
title: List Mail V10 directories
description: Scanning local Apple Mail storage for mbox files
resource: agentmemory://observation/obs_mxoc9802_7dadbf4eba38
tags: ["Apple Mail storage", "mbox format", "macOS file system", "commandrun"]
timestamp: 2026-12-15T06:46:41.090885+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 3
confidence: 1
---
# Summary

The agent executed a shell command to list the contents of two specific Mail V10 subdirectories. This was done to identify available .mbox files for further processing or analysis.

## Facts
- First directory (/Users/davec/Library/Mail/V10/5C7C2487-79E5-4187-8B9E-45F2474ACD4A) contains: [Gmail].mbox, Government.mbox, INBOX.mbox, Subscriptions.mbox
- Second directory (/Users/davec/Library/Mail/V10/30012714-CFA4-4EDA-8F29-6F30C6EA5717) contains: Deleted Messages.mbox, Outbox.mbox, Recovered Messages (iCloud).mbox, SendLater.mbox
- Command used timeout and redirection to /tmp for inspection

## Concepts
- Apple Mail storage
- mbox format
- macOS file system

## Files
- `/Users/davec/Library/Mail/V10/5C7C2487-79E5-4187-8B9E-45F2474ACD4A`
- `/Users/davec/Library/Mail/V10/30012714-CFA4-4EDA-8F29-6F30C6EA5717`

_Importance: 3 · Confidence: 1_
