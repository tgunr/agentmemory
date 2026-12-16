---
type: CommandRun
title: List Calendar Names
description: Checking for icalBuddy or using AppleScript to list available calendars
resource: agentmemory://observation/obs_mwz3zgaf_5978bb65a0f7
tags: ["AppleScript", "icalBuddy", "Calendar automation", "commandrun"]
timestamp: 2026-11-27T15:00:53.943359+00:00
source: agentmemory
session_id: local-aa885a835849a59d1e60d10489cb5adfb6225048ff2dff5bdaed1457f0929a1d
importance: 2
confidence: 1
---
# Summary

The system attempted to retrieve calendar information using icalBuddy, but fell back to an AppleScript command because icalBuddy was not found. This successfully returned a list of available user and system calendars.

## Facts
- Tried executing icalBuddy with TZ=America/Chicago
- Fallback to AppleScript 'tell application \"Calendar\" to get name of every calendar' successful
- Calendars found: davec@carltontc.com, Holidays in United States, carltontechconsulting@gmail.com, Personal, Family, Ranch, CTC, Scheduled Reminders, Birthdays, Siri Suggestions

## Concepts
- AppleScript
- icalBuddy
- Calendar automation

_Importance: 2 · Confidence: 1_
