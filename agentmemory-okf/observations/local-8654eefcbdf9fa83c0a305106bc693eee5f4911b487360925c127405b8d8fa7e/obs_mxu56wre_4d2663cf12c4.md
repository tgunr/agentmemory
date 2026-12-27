---
type: discovery
title: Mapped reminders-kanban op dispatch between Python and Swift
description: grep for helper.run calls and Swift op dictionary
resource: agentmemory://observation/obs_mxu56wre_4d2663cf12c4
tags: ["op dispatch", "Swift-Python bridge", "helper.run", "reminders plugin", "discovery"]
timestamp: 2026-12-19T08:15:32.954012+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

Investigated how the reminders-kanban plugin bridges Python and Swift by searching for helper.run invocations and the Swift operation dispatch table. The Python code calls helper.run for read, lists, and read_many operations, while Swift maps those string op names to concrete handler functions in main.swift.

## Facts
- Python side: helper.run("read", id=identity) in workflow/source.py:23
- Python side: helper.run("lists"), helper.run("read_many", calendarIds=selected) in api/preview.py:127,132,157,179
- Swift side: op dictionary maps lists->listLists, read->readReminder, read_many->readReminders, create->createReminder, edit->editReminder in native/reminders-helper/main.swift:21-29
- Command ran in /home/davec/.hermes/plugins/reminders-kanban with exit code 0

## Concepts
- op dispatch
- Swift-Python bridge
- helper.run
- reminders plugin

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/workflow/source.py`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/api/preview.py`
- `/home/davec/.hermes/plugins/reminders-kanban/native/reminders-helper/main.swift`

_Importance: 5 · Confidence: 1_
