---
type: CommandRun
title: Failed to open Categorize Panel Voice app on macOS
description: Terminal command returned exit code 1 with LSOpenURLs error
resource: agentmemory://observation/obs_mwzf93ww_86c4e9383b28
tags: ["macOS open command", "LSOpenURLs error -600", "app bundle launch failure", "commandrun"]
timestamp: 2026-11-27T20:16:20.240639+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 2
confidence: 1
---
# Summary

Attempted to launch the macOS app bundle Categorize Panel Voice.app from the user's Applications folder using the open command. The operation failed with error -600 (_LSOpenURLsWithCompletionHandler), indicating the app could not be opened, possibly because it does not exist or is not a valid app bundle.

## Facts
- Command: open -W "$HOME/Applications/Categorize Panel Voice.app" 2>&1
- Tool: terminal, timeout: 15s, duration: 780ms
- Error: _LSOpenURLsWithCompletionHandler() failed with error -600.
- Exit code: 1, status: error, is_error: true

## Concepts
- macOS open command
- LSOpenURLs error -600
- app bundle launch failure

## Files
- `$HOME/Applications/Categorize Panel Voice.app`

_Importance: 2 · Confidence: 1_
