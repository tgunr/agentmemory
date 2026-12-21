---
type: discovery
title: Inspected Reminders.app AppleScript dictionary
description: Automated sdef inspection of Reminders.app via execute_code
resource: agentmemory://observation/obs_mvzfnhj6_96f42b7243aa
tags: ["AppleScript dictionary", "sdef", "Reminders.app automation", "scriptable reminder properties", "Cocoa app scriptability", "discovery"]
timestamp: 2026-11-02T15:47:48.716141+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 6
confidence: 1
---
# Summary

Inspection of Reminders.app's sdef dictionary confirmed the AppleScript schema for reminders, including identifiers, notes, completion and due dates, and priority. This supports scripted Reminders automation. A grep for url returned no matching lines in the captured output.

## Facts
- Ran sdef /System/Applications/Reminders.app and searched for the reminder class; captured the class definition starting near line 90.
- The reminder class has code remi, plural reminders, inherits item, and description "A reminder in the Reminders application".
- Access groups are com.apple.Reminders.read-write with access rw and com.apple.Reminders.read with access r; cocoa class is TTRMScriptableReminder.
- Captured properties include name (pnam, text, key name); id (ID, text, read-only, key identifier); container (cntr, list of reminder, read-only, key container); creation date (ascd, date, read-only, key createdAt); modification date (asmo, date, read-only, key modifiedAt); body (body, text, key notes); completed (comb, boolean, key isCompleted); completion date (comd, date, key completedAt); due date (dued, date, key dueAt); allday due date (adue, date, key allDayDueAt); remind me date (rmdt, date, key remindMeAt); and priority (prio, integer, key priority).
- Due date sets both date and time; allday due date sets only a date.
- Priority values are 0 for no priority, 1-4 for high, 5 for medium, and 6-9 for low.
- A grep for url in the sdef output returned no matching lines.

## Concepts
- AppleScript dictionary
- sdef
- Reminders.app automation
- scriptable reminder properties
- Cocoa app scriptability

## Files
- `/System/Applications/Reminders.app`

_Importance: 6 · Confidence: 1_
