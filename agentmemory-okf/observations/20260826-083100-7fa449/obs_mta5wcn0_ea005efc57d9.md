---
type: file_write
title: Created mini-restore.sh to relaunch suspended macOS apps
description: Post-tool write of a bash restore script under ~/.hermes/scripts
resource: agentmemory://observation/obs_mta5wcn0_ea005efc57d9
tags: ["macOS shell scripting", "app launch via osascript", "suspended app restoration", "Ollama service restart", "dry-run flag", "file_write"]
timestamp: 2026-08-26T14:01:07.066824+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

Created a bash script to recover apps quit by mini-suspend after restoration is requested. It reads saved app state, relaunches apps, conditionally restarts Ollama, and removes state so repeated restores are no-ops. The host guard and dry-run mode make it safer to use across machines or test runs.

## Facts
- Wrote /Users/davec/.hermes/scripts/mini-restore.sh, 2068 bytes, verified; no linter was available for .sh files.
- Script restores apps suspended by mini-suspend by reading $HOME/.hermes/mini-suspend-state.txt and relaunching listed apps with osascript, falling back to open -a.
- It restarts Ollama only when $HOME/.hermes/mini-suspend-ollama.flag exists, then removes that flag and clears the suspend state file on success.
- It refuses to run unless the hostname contains mini, exiting with status 2 otherwise, and supports --dry-run without starting anything.
- It defines BACKDROP_APPS including Google Drive, CleanShot X, ScreenFloat, Dropzone 5, PopClip, Paletro, Supercharge, Typinator, Hazel, Raycast, and Paste, but the actual relaunch list comes from the state file.

## Concepts
- macOS shell scripting
- app launch via osascript
- suspended app restoration
- Ollama service restart
- dry-run flag

## Files
- `/Users/davec/.hermes/scripts/mini-restore.sh`

_Importance: 5 · Confidence: 1_
