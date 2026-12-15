---
type: FileRead
title: List Apple Mail Data Directory Contents
description: Exploring /Users/davec/Library/Mail/V10/MailData
resource: agentmemory://observation/obs_mxoc0hge_eb65f050f574
tags: ["macOS Mail Data", "SQLite WAL", "Envelope Index", "Property List (plist)", "fileread"]
timestamp: 2026-12-15T06:39:53.438952+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 3
confidence: 1
---
# Summary

The user listed the contents of the macOS Mail V10 MailData directory. This reveals the structure of the local mail store, specifically identifying the 'Envelope Index' as the central database and noting the presence of SQLite write-ahead logs.

## Facts
- The directory contains 29 entries, including 5 subdirectories.
- The primary database file appears to be 'Envelope Index' (approx. 96.6 MB).
- SQLite WAL/SHM files are present: 'Envelope Index-wal' and 'Envelope Index-shm'.
- Various plist files exist for settings like 'RulesActiveState.plist', 'VIPs.plist', and 'recentSearches.plist'.

## Concepts
- macOS Mail Data
- SQLite WAL
- Envelope Index
- Property List (plist)

## Files
- `/Users/davec/Library/Mail/V10/MailData`

_Importance: 3 · Confidence: 1_
