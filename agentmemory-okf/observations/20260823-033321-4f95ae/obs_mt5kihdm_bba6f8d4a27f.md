---
type: file_write
title: Create resume-mini.sh script
description: Restoration script for GUI apps and Ollama services
resource: agentmemory://observation/obs_mt5kihdm_bba6f8d4a27f
tags: ["bash scripting", "macOS launchd", "AppleScript automation", "state restoration", "launchctl", "file_write"]
timestamp: 2026-08-23T08:51:23.383455+00:00
source: agentmemory
session_id: 20260823_033321_4f95ae
importance: 5
confidence: 1
---
# Summary

Created a bash script to complement a suspension workflow. It parses a JSON state file to relaunch specific GUI apps and reload macOS launchd agents for Ollama, ensuring the environment returns to its pre-suspended state.

## Facts
- Script restores state previously saved by suspend-mini.sh
- Reads state from $HOME/.hermes/suspend-mini-state.json
- Uses osascript and open to relaunch GUI applications
- Uses launchctl load/bootstrap to reload Ollama launchd jobs
- Includes a --dry-run mode for planning
- Restricted to hosts matching *mini* pattern

## Concepts
- bash scripting
- macOS launchd
- AppleScript automation
- state restoration
- launchctl

## Files
- `/Users/davec/.hermes/scripts/resume-mini.sh`

_Importance: 5 · Confidence: 1_
