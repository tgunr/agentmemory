---
type: discovery
title: Viewed macos-memory-optimization resume-mini.sh skill script
description: skill_view tool retrieved the resume script for macOS app relaunch
resource: agentmemory://observation/obs_mta4v5h6_782f4f2033bd
tags: ["macos memory optimization", "osascript app launch", "bash suspend/resume script", "状態ファイル", "discovery"]
timestamp: 2026-08-26T13:32:11.512725+00:00
source: agentmemory
session_id: 20260826_083100_7fa449
importance: 3
confidence: 1
---
# Summary

The skill_view tool was invoked to inspect the macos-memory-optimization skill, specifically the resume-mini.sh script. This bash script relaunches GUI applications previously suspended by suspend-mini.sh by reading a saved state file, using osascript with an open -a fallback, and clearing the state file afterward. It includes a host guard for "mini" and a dry-run mode for safety.

## Facts
- Skill name: macos-memory-optimization
- Script path: scripts/resume-mini.sh
- Source path: /Users/davec/.hermes/skills/macos/macos-memory-optimization/scripts/resume-mini.sh
- Target host restriction: only runs on hostname matching "mini"
- State file: $HOME/.hermes/suspend-mini-state.json
- Supports --dry-run flag to print plan without launching
- Relaunches apps via osascript, falls back to open -a
- Deletes state file after successful resume
- Ollama is not auto-started; user must restart it manually on the Mac

## Concepts
- macos memory optimization
- osascript app launch
- bash suspend/resume script
- 状態ファイル

## Files
- `scripts/resume-mini.sh`

_Importance: 3 · Confidence: 1_
