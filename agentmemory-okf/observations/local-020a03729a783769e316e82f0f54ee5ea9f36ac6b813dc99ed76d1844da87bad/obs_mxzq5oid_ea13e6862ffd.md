---
type: CommandRun
title: Listed unread emails via himalaya CLI
description: Ran terminal command to check iCloud and Gmail unread inboxes
resource: agentmemory://observation/obs_mxzq5oid_ea13e6862ffd
tags: ["himalaya CLI email client", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T06:01:18.421948+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to list unread emails from iCloud and Gmail accounts using the himalaya CLI tool. The command successfully returned unread message headers from both accounts, showing subject lines and message IDs. No errors occurred during execution.

## Facts
- Tool: terminal, command ran in /tmp directory
- Used himalaya envelope list for accounts "default" (iCloud) and "gmail"
- Command exit code: 0, no error, duration 2935ms
- Displayed up to 20 unread messages per account with starred marker "┆ *"
- Sample subjects include TurnKey security alert, Plex sign-ins, Daily Ground newsletters

## Concepts
- himalaya CLI email client
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
