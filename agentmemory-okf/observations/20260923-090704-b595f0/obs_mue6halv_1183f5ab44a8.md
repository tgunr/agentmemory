---
type: CommandRun
title: Decompiled Mail rule AppleScript for DEVONthink filing
description: osadecompile of Mail Rule - File messages & attachments hierarchically.scpt
resource: agentmemory://observation/obs_mue6halv_1183f5ab44a8
tags: ["AppleScript Mail rules", "DEVONthink DNtp integration", "osadecompile", "commandrun"]
timestamp: 2026-09-23T14:08:11.247753+00:00
source: agentmemory
session_id: 20260923_090704_b595f0
importance: 5
confidence: 1
---
# Summary

Decompiled an AppleScript Mail rule that files incoming messages and their attachments into DEVONthink. The script builds a mailbox path hierarchy, creates a record per message in a destination database, triggers smart rules on import, and separately imports attachments into an Attachments subgroup. This reveals the existing automation logic for email archival.

## Facts
- Command: osadecompile on "/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - File messages & attachments hierarchically.scpt"
- Script created by Christian Grunenberg, copyright 2012-2020
- Script runs via Mail's "perform mail action with messages" handler
- Integrates with DEVONthink via application id "DNtp"
- Creates location groups based on Mail mailbox hierarchy under "/Apple Mail"
- Imports messages as .eml records with subject, dates, sender, source, read status
- Saves attachments to temp folder and imports them into an "Attachments" subgroup
- Exit code 0, no errors

## Concepts
- AppleScript Mail rules
- DEVONthink DNtp integration
- osadecompile

## Files
- `/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - File messages & attachments hierarchically.scpt`

_Importance: 5 · Confidence: 1_
