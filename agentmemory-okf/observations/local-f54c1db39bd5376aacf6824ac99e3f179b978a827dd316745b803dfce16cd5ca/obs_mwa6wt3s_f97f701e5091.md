---
type: CommandRun
title: Set ProcessType=Interactive in ollama-lan LaunchAgent plist
description: macOS LaunchAgent configuration backup and plist edit
resource: agentmemory://observation/obs_mwa6wt3s_f97f701e5091
tags: ["macOS LaunchAgent", "plist configuration", "PlistBuddy", "ProcessType", "commandrun"]
timestamp: 2026-11-10T04:28:35.029801+00:00
source: agentmemory
session_id: local-f54c1db39bd5376aacf6824ac99e3f179b978a827dd316745b803dfce16cd5ca
importance: 5
confidence: 1
---
# Summary

A terminal command backed up the ollama-lan LaunchAgent plist, added or set the ProcessType key to "Interactive", validated the plist syntax with plutil, and confirmed the new value. This configures the LaunchAgent to run in interactive mode rather than background/ad-hoc.

## Facts
- Modified /Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist
- Backed up original plist to .bak-YYYYMMDD-HHMMSS before editing
- Added/set :ProcessType key to string value "Interactive" via PlistBuddy
- plutil -lint returned OK, confirming valid plist XML
- Verified ProcessType prints as "Interactive", exit code 0

## Concepts
- macOS LaunchAgent
- plist configuration
- PlistBuddy
- ProcessType

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.ollama-lan.plist`

_Importance: 5 · Confidence: 1_
