---
type: discovery
title: DEVONthink Mail rule script extracts URLs from email messages
description: osadecompile of Mail Rule - Add links to DEVONthink.scpt by Christian Grunenberg
resource: agentmemory://observation/obs_mue6hdiq_803e5b5e6ac2
tags: ["AppleScript Mail rules", "DEVONthink automation", "URL extraction from email", "macOS automation", "discovery"]
timestamp: 2026-09-23T14:08:15.021507+00:00
source: agentmemory
session_id: 20260923_090704_b595f0
importance: 5
confidence: 1
---
# Summary

Decompiled a macOS Mail rule AppleScript that automates saving links from emails into DEVONthink. The script iterates over messages selected by a Mail rule, converts each message source to a rich-text record in DEVONthink's incoming group, extracts all http/https URLs, and creates unique bookmark records for them, then triggers smart rule import events. This reveals an existing automation pipeline connecting Apple Mail to DEVONthink for link archiving.

## Facts
- Script path: /Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - Add links to DEVONthink.scpt
- Author: Christian Grunenberg, created Wed Apr 29 2020, copyright 2020-2023
- Requires DEVONthink Pro/Server 3
- Runs as a Mail rule action: perform mail action with messages for rule
- Extracts email source, creates a temporary rich-text record in DEVONthink incoming group, extracts URLs from attribute runs beginning with "http"
- Creates DEVONthink bookmark records (type:bookmark) in incoming group for unique http/https URLs not already existing
- Triggers DEVONthink smart rule import event on each created bookmark record
- Deduplicates via theAddedLinks list and checks "exists record with URL theURL" before creating
- osadecompile command exit code 0, output captured via sed lines 1-220

## Concepts
- AppleScript Mail rules
- DEVONthink automation
- URL extraction from email
- macOS automation

## Files
- `/Users/davec/Library/Application Scripts/com.apple.mail/Mail Rule - Add links to DEVONthink.scpt`

_Importance: 5 · Confidence: 1_
