---
type: file_write
title: Create AppleScript for Mail search
description: Automating search for "eufy" in macOS Mail application
resource: agentmemory://observation/obs_mtk8apx8_805d3ca82ee3
tags: ["AppleScript", "macOS Automation", "Mail app scripting", "file_write"]
timestamp: 2026-09-02T15:05:58.454784+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

A new AppleScript was created to programmatically scan the macOS Mail application for messages containing the term "eufy". This allows for automated discovery of specific emails across all configured mailboxes and accounts.

## Facts
- Script iterates through all accounts and mailboxes
- Searches for "eufy" in subject and content
- Returns a list containing mailbox name, account name, and message count
- File saved to /tmp/eufy_search.applescript

## Concepts
- AppleScript
- macOS Automation
- Mail app scripting

## Files
- `/tmp/eufy_search.applescript`

_Importance: 4 · Confidence: 1_
