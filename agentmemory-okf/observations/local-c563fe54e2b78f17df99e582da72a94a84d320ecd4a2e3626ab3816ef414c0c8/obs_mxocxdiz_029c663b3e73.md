---
type: CommandRun
title: List Mail Library directory structure
description: Exploring ~/Library/Mail/ for mail data and version directories
resource: agentmemory://observation/obs_mxocxdiz_029c663b3e73
tags: ["macOS Mail directory structure", "macOS File System", "commandrun"]
timestamp: 2026-12-15T07:05:27.995363+00:00
source: agentmemory
session_id: local-c563fe54e2b78f17df99e582da72a94a84d320ecd4a2e3626ab3816ef414c0c8
importance: 2
confidence: 0.9
---
# Summary

The user executed a command to inspect the contents of the macOS Mail library directory. This was done to identify the specific directory structure and locate where mail data is stored (likely within the UUID subdirectories or MailData).

## Facts
- ~/Library/Mail/ contains PersistenceInfo.plist and a V10 directory.
- The V10 directory contains several UUID-named subdirectories and a MailData directory.

## Concepts
- macOS Mail directory structure
- macOS File System

## Files
- `~/Library/Mail/PersistenceInfo.plist`
- `~/Library/Mail/V10/`
- `~/Library/Mail/V10/MailData`

_Importance: 2 · Confidence: 0.9_
