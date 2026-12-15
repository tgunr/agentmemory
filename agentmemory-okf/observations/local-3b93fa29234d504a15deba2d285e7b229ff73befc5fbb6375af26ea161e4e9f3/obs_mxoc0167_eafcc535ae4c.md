---
type: CommandRun
title: List Mail V10 directory contents
description: Directory inspection of user Mail storage
resource: agentmemory://observation/obs_mxoc0167_eafcc535ae4c
tags: ["macOS Mail storage", "directory structure", "UUID naming convention", "commandrun"]
timestamp: 2026-12-15T06:39:32.335694+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 2
confidence: 1
---
# Summary

The user executed a terminal command to inspect the contents of the macOS Mail V10 directory. The output reveals several UUID-based mail account containers and the MailData directory, confirming the directory structure for further investigation.

## Facts
- Command executed: /bin/ls /Users/davec/Library/Mail/V10
- Directory contains UUID-named folders and a MailData directory
- Exit code 0 indicates successful directory listing

## Concepts
- macOS Mail storage
- directory structure
- UUID naming convention

## Files
- `/Users/davec/Library/Mail/V10`

_Importance: 2 · Confidence: 1_
