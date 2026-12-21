---
type: CommandRun
title: Decompiled Mail rule AppleScript for DEVONthink filing
description: osadecompile output from terminal command
resource: agentmemory://observation/obs_mue6hckl_61ab335db4ff
tags: ["AppleScript", "Mail rules", "DEVONthink integration", "DNtp", "Email archiving", "Attachment handling", "commandrun"]
timestamp: 2026-09-23T14:08:13.792663+00:00
source: agentmemory
session_id: 20260923_090704_b595f0
importance: 5
confidence: 1
---
# Summary

The terminal command decompiled a compiled AppleScript Mail rule that automatically files incoming emails and attachments into a DEVONthink database. The script creates location groups based on the rule name, exports messages as .eml files with sender/date metadata, saves attachments to a temp folder, imports them, and triggers smart rule import events on each record.

## Facts
- Script path: /Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - File messages & attachments.scpt
- Created by Christian Grunenberg on Fri May 25 2012, copyright 2012-2020
- Targets DEVONthink via application id "DNtp"
- Files emails as .eml records and attachments into rule-named groups
- Stages attachments in temporary folder before importing to DEVONthink
- Triggers smart rule import events for message and attachment records
- Uses global inbox if pDatabasePath property is empty

## Concepts
- AppleScript
- Mail rules
- DEVONthink integration
- DNtp
- Email archiving
- Attachment handling

## Files
- `/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - File messages & attachments.scpt`

_Importance: 5 · Confidence: 1_
