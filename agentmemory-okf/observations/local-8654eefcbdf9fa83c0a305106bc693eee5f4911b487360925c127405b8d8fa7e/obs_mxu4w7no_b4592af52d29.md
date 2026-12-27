---
type: CommandRun
title: Inspected reminders-kanban op dispatch in Swift and Python
description: Ran grep and sed in /home/davec/.hermes/plugins/reminders-kanban
resource: agentmemory://observation/obs_mxu4w7no_b4592af52d29
tags: ["operation dispatch", "file write lock", "fcntl.flock", "reminders-kanban", "commandrun"]
timestamp: 2026-12-19T08:07:13.860352+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to inspect how the reminders-kanban plugin dispatches operations, grepping the Swift helper for op handling and printing the first 60 lines of the Python edits module. The output shows both the Swift request parsing at line 61 and the Python action() function, which gates write operations behind an fcntl file lock while leaving reads unrestricted.

## Facts
- Swift file native/reminders-helper/main.swift line 61 parses request["op"] as String
- Python edits.py action(op, **fields) supports ops: read, read_many, create, edit, rk02_retire
- WRITE_LOCK = Path(tempfile.gettempdir()) / "reminders-kanban-writes.lock" using fcntl.flock LOCK_EX
- Write ops create/edit/rk02_retire acquire the lock before calling helper.run; read ops do not
- HelperError is caught and returned as outcome with code, message, and current fields
- Command completed successfully with exit_code 0

## Concepts
- operation dispatch
- file write lock
- fcntl.flock
- reminders-kanban

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/native/reminders-helper/main.swift`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/reminders/edits.py`

_Importance: 5 · Confidence: 1_
