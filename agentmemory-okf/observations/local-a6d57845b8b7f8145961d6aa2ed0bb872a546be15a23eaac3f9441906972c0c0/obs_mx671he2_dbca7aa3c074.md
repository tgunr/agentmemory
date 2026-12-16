---
type: CommandRun
title: Inspect Apple Calendar SQLite schema and property lists
description: Exploring Calendar database structure and configuration files
resource: agentmemory://observation/obs_mx671he2_dbca7aa3c074
tags: ["SQLite schema", "macOS Calendar database", "Property List (plist)", "NSKeyedArchiver", "commandrun"]
timestamp: 2026-12-02T14:00:50.762828+00:00
source: agentmemory
session_id: local-a6d57845b8b7f8145961d6aa2ed0bb872a546be15a23eaac3f9441906972c0c0
importance: 5
confidence: 1
---
# Summary

The agent executed a composite shell command to map the schema of the macOS Calendar SQLite database and inspect the metadata of associated plist files. This provides the structural foundation for interacting with calendar data.

## Facts
- SQLite database tables identified: Alarm, Calendar, CalendarItem, Category, EventAction, Identity, Location, Notification, Participant, Recurrence, etc.
- daily_forecasts.plist modification timestamp: Sep 13 00:00:03 2026
- locations.plist contains NSKeyedArchiver encoded data
- Database path: $HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb

## Concepts
- SQLite schema
- macOS Calendar database
- Property List (plist)
- NSKeyedArchiver

## Files
- `$HOME/Library/Group Containers/group.com.apple.calendar/Calendar.sqlitedb`
- `$HOME/Library/Group Containers/group.com.apple.calendar/daily_forecasts.plist`
- `$HOME/Library/Group Containers/group.com.apple.calendar/locations.plist`

_Importance: 5 · Confidence: 1_
