---
type: CommandRun
title: Unfinished session audit reminder creation logic
description: Read lines 200-300 of unfinished_session_audit.py via terminal
resource: agentmemory://observation/obs_mxuc8vxq_6d907979f976
tags: ["osascript AppleScript bridge", "macOS Reminders automation", "hermes:// deep links", "unfinished_session_audit.py", "commandrun"]
timestamp: 2026-12-19T11:33:02.510651+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 4
confidence: 1
---
# Summary

A terminal command displayed the create_reminder function from the unfinished session audit script. This function automates macOS Reminders using AppleScript invoked through osascript, passing session data safely through environment variables to avoid shell escaping issues. Each reminder includes a hermes:// deep link for navigating back to its source session.

## Facts
- Command read lines 200-300 of /home/davec/.hermes/scripts/unfinished_session_audit.py
- create_reminder(findings) creates one macOS Reminders entry per unfinished session via osascript/AppleScript
- Chat data is passed via environment variables read in AppleScript with system attribute to handle quotes, newlines, and backslashes safely
- Each reminder carries a hermes:// deep link back to its session
- Script ensures the reminder list exists, dedups prior reminders with name prefix "Unfinished Hermes", then adds one reminder per finding
- osascript is the TCC-granted Reminders access path, unlike the remindctl binary

## Concepts
- osascript AppleScript bridge
- macOS Reminders automation
- hermes:// deep links
- unfinished_session_audit.py

## Files
- `/home/davec/.hermes/scripts/unfinished_session_audit.py`

_Importance: 4 · Confidence: 1_
