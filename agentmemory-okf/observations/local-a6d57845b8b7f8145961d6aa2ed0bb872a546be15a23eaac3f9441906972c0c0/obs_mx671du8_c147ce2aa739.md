---
type: CommandRun
title: System environment and calendar data discovery
description: Checking available terminal tools and macOS calendar directory structure
resource: agentmemory://observation/obs_mx671du8_c147ce2aa739
tags: ["macOS Group Containers", "SQLite WAL mode", "himalaya calendar", "calcurse", "khal", "commandrun"]
timestamp: 2026-12-02T14:00:46.160580+00:00
source: agentmemory
session_id: local-a6d57845b8b7f8145961d6aa2ed0bb872a546be15a23eaac3f9441906972c0c0
importance: 3
confidence: 1
---
# Summary

The agent ran a compound command to audit available CLI tools and inspect the local macOS Calendar database files. This identifies the presence of SQLite databases for calendar events within the Apple Group Container.

## Facts
- himalaya account 'default' is configured.
- calcurse and khal binaries were checked (command -v status unknown from output but part of command).
- macOS Calendar container directory exists at ~/Library/Group Containers/group.com.apple.calendar.
- Calendar data is stored in Calendar.sqlitedb with WAL mode enabled.

## Concepts
- macOS Group Containers
- SQLite WAL mode
- himalaya calendar
- calcurse
- khal

## Files
- `~/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb`

_Importance: 3 · Confidence: 1_
