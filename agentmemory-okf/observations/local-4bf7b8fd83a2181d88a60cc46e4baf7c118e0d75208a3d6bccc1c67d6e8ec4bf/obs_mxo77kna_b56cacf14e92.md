---
type: FileRead
title: List Gmail mbox directory contents
description: Inspecting macOS Mail application storage
resource: agentmemory://observation/obs_mxo77kna_b56cacf14e92
tags: ["mbox format", "macOS Mail storage", "email directory structure", "fileread"]
timestamp: 2026-12-15T04:25:26.086885+00:00
source: agentmemory
session_id: local-4bf7b8fd83a2181d88a60cc46e4baf7c118e0d75208a3d6bccc1c67d6e8ec4bf
importance: 2
confidence: 1
---
# Summary

The tool read the contents of the Gmail .mbox directory to understand the mailbox structure. This provides a map of available mail folders for further data extraction or analysis.

## Facts
- Path: /Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/[Gmail].mbox
- Directory contains 8 entries: 7 subdirectories (All Mail, Drafts, Important, Sent Mail, Spam, Starred, Trash) and 1 Info.plist file
- The directory structure follows macOS Mail v10 conventions

## Concepts
- mbox format
- macOS Mail storage
- email directory structure

## Files
- `/Users/davec/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/[Gmail].mbox`

_Importance: 2 · Confidence: 1_
