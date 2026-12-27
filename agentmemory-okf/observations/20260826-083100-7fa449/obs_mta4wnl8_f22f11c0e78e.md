---
type: Search
title: Found suspend-mini/resume-mini scripts across Hermes
description: search_files for "suspend-mini|resume-mini" in /Users/davec/.hermes returned 47 matches
resource: agentmemory://observation/obs_mta4wnl8_f22f11c0e78e
tags: ["shell script automation", "macOS memory optimization", "osascript GUI app control", "host guard restriction", "dry-run mode", "search"]
timestamp: 2026-08-26T13:33:21.642061+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

A file content search for suspend-mini|resume-mini in the Hermes directory uncovered multiple versions of shell scripts that suspend/resume GUI apps and Ollama on a remote Mac (mini.local) to free RAM. The scripts support dry-run mode, host restriction guards, and optional Ollama server control, with state saved to a JSON or text file. A reference document notes that a gateway command guard previously blocked a script using launchctl bootout.

## Facts
- 47 total matches found across multiple files
- Scripts exist in /Users/davec/.hermes/skills/macos/macos-memory-optimization/scripts/, /Users/davec/.hermes/skills/macos/macos-process-control/scripts/, and /Users/davec/.hermes/scripts/
- suspend-mini.sh quits idle GUI apps on mini.local to free RAM, supports --dry-run and --ollama flags
- resume-mini.sh relaunches the saved quit-list and can restart Ollama
- Both scripts enforce host guard: only run on mini.local, exit 2 otherwise
- State stored in $HOME/.hermes/suspend-mini-state.txt or .json depending on version
- Reference doc mentions gateway-command-guard blocked a version containing literal 'launchctl bootout'

## Concepts
- shell script automation
- macOS memory optimization
- osascript GUI app control
- host guard restriction
- dry-run mode

## Files
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/SKILL.md`
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/scripts/suspend-mini.sh`
- `/Users/davec/.hermes/skills/macos/macos-memory-optimization/scripts/resume-mini.sh`
- `/Users/davec/.hermes/skills/macos/macos-process-control/SKILL.md`
- `/Users/davec/.hermes/skills/macos/macos-process-control/scripts/suspend-mini.sh`
- `/Users/davec/.hermes/skills/macos/macos-process-control/scripts/resume-mini.sh`
- `/Users/davec/.hermes/skills/macos/macos-process-control/references/gateway-command-guard.md`
- `/Users/davec/.hermes/scripts/suspend-mini.sh`
- `/Users/davec/.hermes/scripts/resume-mini.sh`

_Importance: 5 · Confidence: 1_
