---
type: CommandRun
title: remindctl edit help retrieved via terminal
description: Viewed usage and options for the remindctl edit subcommand
resource: agentmemory://observation/obs_mxma995l_24cd81b060b0
tags: ["remindctl CLI", "EventKit reminders", "command-line interface help", "commandrun"]
timestamp: 2026-12-13T20:15:11.001528+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 2
confidence: 1
---
# Summary

A terminal command displayed the help text for remindctl edit, which edits reminders by index or ID prefix. The command completed successfully and documented options for title, list, dates, alarm, notes, URL, recurrence, priority, format, and completion status. The output also notes that EventKit cannot set the Urgent flag, which must be done in Reminders.app.

## Facts
- Tool: terminal; command: remindctl edit --help 2&>1 | head -30
- Exit code: 0; status: ok; no error message
- remindctl edit modifies an existing reminder using an index or ID prefix from show output
- Available options: --title, --list, --list-id, --due, --alarm, --notes, --url, --repeat, --priority, --format
- Repeat values: daily, weekly, biweekly, monthly, yearly, every N days/weeks/months/years
- Priority values: none, low, medium, high
- Format values: standard, table, plain, json, quiet
- EventKit does not expose the Urgent toggle; enable it in Reminders.app

## Concepts
- remindctl CLI
- EventKit reminders
- command-line interface help

_Importance: 2 · Confidence: 1_
