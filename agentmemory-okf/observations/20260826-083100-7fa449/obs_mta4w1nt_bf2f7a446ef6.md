---
type: FileRead
title: read resume-mini.sh shell script
description: /Users/davec/.hermes/scripts/resume-mini.sh
resource: agentmemory://observation/obs_mta4w1nt_bf2f7a446ef6
tags: ["shell script", "app resume/restore", "macOS", "osascript", "state file", "dry-run", "fileread"]
timestamp: 2026-08-26T13:32:53.222862+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 2
confidence: 1
---
# Summary

Read the resume-mini.sh helper script, which restores GUI applications recorded in a suspend state file on mini.local hosts. It conditionally restarts Ollama based on a flag file left by suspend-mini, supports dry-run mode, and clears state after resuming.

## Facts
- Script relaunches GUI apps previously quit by suspend-mini, using state file $HOME/.hermes/suspend-mini-state.txt
- Only runs on hosts matching *mini*; exits with code 2 on other hosts
- Supports --dry-run flag to preview actions without launching anything
- Launches each app via osascript tell application, falling back to open -a
- Restarts Ollama via open -a Ollama if $HOME/.hermes/suspend-mini-ollama.flag exists, then removes the flag
- Deletes the state file after successful resume; 56 lines, 1702 bytes

## Concepts
- shell script
- app resume/restore
- macOS
- osascript
- state file
- dry-run

## Files
- `/Users/davec/.hermes/scripts/resume-mini.sh`

_Importance: 2 · Confidence: 1_
