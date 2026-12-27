---
type: FileRead
title: Viewed macos-memory-optimization skill script
description: skill_view returned scripts/suspend-mini.sh
resource: agentmemory://observation/obs_mta4v5hh_3e2d75fb362b
tags: ["macOS memory optimization", "osascript", "Hermes gateway launchctl blocked", "suspend-mini / resume-mini", "fileread"]
timestamp: 2026-08-26T13:32:11.523389+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 5
confidence: 1
---
# Summary

A skill_view call retrieved the suspend-mini.sh script, which frees RAM on a macOS "mini" host by quitting non-protected GUI applications via osascript. It includes dry-run support, RAM before/after reporting, state persistence for resumption, and explicitly avoids launchctl because the Hermes gateway blocks it.

## Facts
- Skill name: macos-memory-optimization
- File: scripts/suspend-mini.sh (source: /Users/davec/.hermes/skills/macos/macos-memory-optimization/scripts/suspend-mini.sh)
- Script quits idle GUI apps on a remote Mac to free RAM using pure osascript
- Does NOT use launchctl because it is blocked from the Hermes gateway
- Only runs on hosts whose hostname contains "mini"; protected apps: Hermes|Finder
- Supports --dry-run to print plan without changes
- Calculates available RAM via sysctl hw.pagesize and vm_stat (free+inactive+purgeable pages)
- Saves quit list to $HOME/.hermes/suspend-mini-state.json for resume via resume-mini.sh
- Ollama launchd server is not stopped here; stopping launchd is blocked from Hermes

## Concepts
- macOS memory optimization
- osascript
- Hermes gateway launchctl blocked
- suspend-mini / resume-mini

## Files
- `scripts/suspend-mini.sh`

_Importance: 5 · Confidence: 1_
