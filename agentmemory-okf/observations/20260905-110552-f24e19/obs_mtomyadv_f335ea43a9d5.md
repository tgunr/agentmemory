---
type: file_edit
title: Patched macos-process-control skill with launchctl setenv docs
description: skill_manage added GUI-session environment variable documentation
resource: agentmemory://observation/obs_mtomyadv_f335ea43a9d5
tags: ["macOS launchctl setenv", "LaunchAgent RunAtLoad", "GUI session environment variables", "launchctl bootstrap gui domain", "file_edit"]
timestamp: 2026-09-05T17:07:17.387639+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

The skill_manage tool patched the macos-process-control skill by replacing its Verification section with expanded documentation on using launchctl setenv for macOS GUI-session environment variables, including persistence via LaunchAgent and a domain pitfall warning, then kept the original dry-run verification note. The patch succeeded with file_path null, indicating an in-skill text edit rather than a filesystem write.

## Facts
- Skill name: macos-process-control
- Action: patch applied successfully (1 operation)
- Added documentation for launchctl setenv to set macOS GUI-session environment variables
- launchctl setenv applies immediately to login session but does not survive reboot
- Persistence requires a RunAtLoad LaunchAgent in ~/Library/LaunchAgents/ bootstrapped via launchctl bootstrap gui/$(id -u)
- Pitfall: running setenv inside a LaunchAgent's ProgramArguments targets the wrong domain and the variable does not stick
- Verification step retained: dry-run to confirm quit list omits Hermes/Finder

## Concepts
- macOS launchctl setenv
- LaunchAgent RunAtLoad
- GUI session environment variables
- launchctl bootstrap gui domain

## Files
- `macos-process-control`

_Importance: 5 · Confidence: 1_
