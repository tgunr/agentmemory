---
type: FileRead
title: Apple Notes skill reference viewed
description: macos-integrations skill reference for managing Apple Notes via memo CLI
resource: agentmemory://observation/obs_mtkb7t30_ac4d88457a09
tags: ["Apple Notes", "memo CLI", "AppleScript", "macOS automation", "fileread"]
timestamp: 2026-09-02T16:27:41.431081+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

Viewed the Apple Notes reference for the macos-integrations skill, covering the memo CLI workflow for creating, viewing, searching, editing, moving, and exporting notes. Includes prerequisites, limitations, and a duplicate-check rule for programmatic note creation.

## Facts
- Manages Apple Notes from terminal using `memo` (brew tap antoniorodr/memo)
- Requires macOS Notes.app and Automation access granted in System Settings
- View commands: `memo notes`, `-f "Folder"`, `-s "query"`
- Create: `memo notes -a` interactive or `memo notes -a "Title"` quick add
- Edit: `memo notes -e`; Delete: `memo notes -d`; Move: `memo notes -m`; Export: `memo notes -ex`
- Cannot edit notes containing images or attachments; interactive prompts need terminal access (pty=true)
- AppleScript fallback available in applescript-workaround.md for headless/non-interactive use
- Rule: check for duplicates before programmatic creation since retries can create multiples

## Concepts
- Apple Notes
- memo CLI
- AppleScript
- macOS automation

## Files
- `/Users/davec/.hermes/skills/apple/macos-integrations/references/apple-notes.md`

_Importance: 3 · Confidence: 1_
