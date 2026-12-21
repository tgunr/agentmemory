---
type: CommandRun
title: List macOS Mail directory contents and sizes
description: Inspecting ~/Library/Mail structure and disk usage
resource: agentmemory://observation/obs_mtk8f32z_4bfd951c139e
tags: ["macOS Mail data store", "disk usage inspection", "V10 mailbox format", "local email files", "commandrun"]
timestamp: 2026-09-02T15:09:22.135545+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 2
confidence: 1
---
# Summary

The agent listed the macOS Mail library to inspect its layout and size. It found a V10 store consuming 1.7G plus PersistenceInfo.plist, indicating where local email data (and likely attachments/mailboxes) lives on this machine.

## Facts
- ~/Library/Mail contains PersistenceInfo.plist (381 bytes) and a V10 directory
- V10 is 7 entries (drwxr-xr-x@ 7) last modified Apr 9 12:39
- du reports V10 at 1.7G; PersistenceInfo.plist at 4.0K
- Parent ~/Library has 119 entries and was modified Aug 31 08:46
- Command exited with code 0 and no errors

## Concepts
- macOS Mail data store
- disk usage inspection
- V10 mailbox format
- local email files

## Files
- `/Users/davec/Library/Mail/PersistenceInfo.plist`
- `/Users/davec/Library/Mail/V10`

_Importance: 2 · Confidence: 1_
