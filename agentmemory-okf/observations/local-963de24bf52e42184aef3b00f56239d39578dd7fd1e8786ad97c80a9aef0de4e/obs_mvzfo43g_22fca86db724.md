---
type: file_edit
title: Remove URL property from reminder creation in audit script
description: Patch applied via execute_code to unfinished_session_audit.py
resource: agentmemory://observation/obs_mvzfo43g_22fca86db724
tags: ["AppleScript Reminders", "hermes_tools.patch", "Python script patching", "reminder URL property", "file_edit"]
timestamp: 2026-11-02T15:48:17.975833+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 6
confidence: 1
---
# Summary

A Python script that appears to generate AppleScript reminders was patched to stop reading an HM_URL_ system attribute and to omit the URL field from new reminders. This changes reminder behavior by removing URL data from created reminders.

## Facts
- Tool execute_code ran a hermes_tools.patch on /Users/davec/.hermes/scripts/unfinished_session_audit.py and returned status success with exit_code 0.
- The diff around line 237 removes the line `set theURL to system attribute ("HM_URL_" & sfx)` from the AppleScript generation logic.
- The reminder creation was changed from `{name:theName, body:theBody, url:theURL, due date:dueD}` to `{name:theName, body:theBody, due date:dueD}`, so the URL property is no longer passed to the reminder.
- The patch output captured 686 bytes of stdout and completed in 0.05 seconds.

## Concepts
- AppleScript Reminders
- hermes_tools.patch
- Python script patching
- reminder URL property

## Files
- `/Users/davec/.hermes/scripts/unfinished_session_audit.py`

_Importance: 6 · Confidence: 1_
