---
type: FileRead
title: Viewed suspend-mini.sh memory optimization script
description: macos-memory-optimization skill script for quitting idle GUI apps on a remote Mac
resource: agentmemory://observation/obs_mta5xd7s_77a1b5f04b01
tags: ["macOS memory optimization", "osascript automation", "bash scripting", "fileread"]
timestamp: 2026-08-26T14:01:54.469843+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full suspend-mini.sh script. It is a bash/osascript utility for freeing RAM on a remote Mac by quitting non-protected GUI apps, with dry-run support and state persistence for resume.

## Facts
- Script path: /Users/davec/.hermes/skills/macos/macos-memory-optimization/scripts/suspend-mini.sh
- Runs only on a host whose hostname contains TARGET_HOST ("mini")
- Never quits protected apps matching "Hermes|Finder"
- Supports --dry-run to print plan without changes
- Calculates available RAM from vm_stat pages free, inactive, and purgeable
- Quits GUI apps via osascript, escalating to kill and kill -9 if needed
- Saves quit list to $HOME/.hermes/suspend-mini-state.json
- Does not stop Ollama's launchd server; requires local launchctl command

## Concepts
- macOS memory optimization
- osascript automation
- bash scripting

## Files
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/scripts/suspend-mini.sh`

_Importance: 4 · Confidence: 1_
