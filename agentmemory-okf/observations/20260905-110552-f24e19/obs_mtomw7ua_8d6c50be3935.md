---
type: discovery
title: Viewed macos-process-control skill documentation
description: skill_view for Hermes macOS process and daemon control
resource: agentmemory://observation/obs_mtomw7ua_8d6c50be3935
tags: ["macOS process control", "Hermes scripts", "launchd daemons", "osascript GUI automation", "vm_stat memory measurement", "bash 3.2 compatibility", "discovery"]
timestamp: 2026-09-05T17:05:40.780612+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

The agent retrieved the macos-process-control skill, which documents Hermes-safe patterns for managing macOS processes and daemons. It covers RAM measurement with vm_stat, GUI app lifecycle via osascript, graceful quit with kill fallback, and launchd wrapper directory-creation rules to prevent boot failures. This matters because these patterns run through Hermes quick_command or SSH sessions where direct UI interaction is impossible.

## Facts
- Skill name: macos-process-control; description: Control macOS processes and daemons from Hermes scripts.
- macOS ships bash 3.2 by default with no mapfile; use while IFS= read -r loops instead.
- vm_stat numbers carry a trailing dot that breaks shell arithmetic; strip with tr -d '.' before arithmetic.
- osascript is reachable over SSH and can gracefully quit/launch GUI apps, unlike kill.
- Host-specific actions should be guarded behind a hostname check to avoid running on the wrong machine.
- launchd wrapper pitfall: after changing model/log paths, mkdir -p the target directory tree and log file parents before the exec ollama serve line to avoid launchctl 5: Input/output error.
- Recipes included: measure free RAM via vm_stat/sysctl, list foreground GUI apps via osascript/System Events, graceful quit with kill fallback and state file for resume.

## Concepts
- macOS process control
- Hermes scripts
- launchd daemons
- osascript GUI automation
- vm_stat memory measurement
- bash 3.2 compatibility

## Files
- `macos-process-control`

_Importance: 5 · Confidence: 1_
