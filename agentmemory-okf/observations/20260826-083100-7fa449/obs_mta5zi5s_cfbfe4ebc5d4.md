---
type: file_write
title: Wrote mini-restore.sh script to relaunch suspended GUI apps
description: Hermes scripts directory on mini.local
resource: agentmemory://observation/obs_mta5zi5s_cfbfe4ebc5d4
tags: ["shell script automation", "GUI app suspend/restore", "state file persistence", "file_write"]
timestamp: 2026-08-26T14:03:34.189499+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

A companion restore script was written for the mini-suspend system. It reads a persisted list of GUI apps and relaunches them via osascript/open, then clears the state file. Notably, Ollama is excluded from auto-restart by design since TurboQuant serves as the local provider.

## Facts
- Wrote 1465 bytes to /Users/davec/.hermes/scripts/mini-restore.sh
- Script relaunches apps listed in $HOME/.hermes/mini-suspend-state.txt
- Refuses to run on hosts that don't match *mini* (exit code 2)
- Explicitly does NOT restart Ollama; TurboQuant is the local provider
- Supports --dry-run flag to preview without launching
- Uses osascript then open -a as fallback to launch each app
- Deletes the state file after successful restore

## Concepts
- shell script automation
- GUI app suspend/restore
- state file persistence

## Files
- `/Users/davec/.hermes/scripts/mini-restore.sh`

_Importance: 5 · Confidence: 1_
