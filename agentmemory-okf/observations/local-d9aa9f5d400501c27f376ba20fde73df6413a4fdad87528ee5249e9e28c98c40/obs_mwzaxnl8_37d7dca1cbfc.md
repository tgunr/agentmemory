---
type: CommandRun
title: Generated BTT keyboard-shortcut trigger import URL
description: Created a btt:// URL for a Categorize Panel shortcut that runs an AppleScript via bash
resource: agentmemory://observation/obs_mwzaxnl8_37d7dca1cbfc
tags: ["BTT URL scheme", "keyboard shortcut trigger", "shell task action", "osascript", "AppleScript", "commandrun"]
timestamp: 2026-11-27T18:15:27.404389+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 6
confidence: 1
---
# Summary

The agent generated a BTT import URL for a keyboard shortcut named Categorize Panel that invokes an AppleScript through a shell action. The URL was saved to /tmp/btt-import-url.txt and the command succeeded; a script-execution approval flag was auto-approved by a previously saved always rule.

## Facts
- A Python3 script built a BTT import URL using the btt://add_new_trigger/?json= scheme with URL-encoded JSON.
- The trigger is BTTTriggerType 0, BTTTriggerTypeKeyboardShortcut, with BTTShortcutKeyCode 122 and BTTShortcutModifierKeys 8388608, described as Categorize Panel.
- The action uses BTTPredefinedActionType 206 and a shell task configured as /bin/bash that runs osascript "$HOME/Applications/categorize-panel.scpt".
- The generated URL was written to /tmp/btt-import-url.txt and the command exited with code 0 and no error.
- The command was flagged for script execution via the -e/-c flag and auto-approved by an existing 'always' approval saved by the user.

## Concepts
- BTT URL scheme
- keyboard shortcut trigger
- shell task action
- osascript
- AppleScript

## Files
- `/tmp/btt-import-url.txt`

_Importance: 6 · Confidence: 1_
