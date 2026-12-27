---
type: file_edit
title: Add Hermes desktop troubleshooting notes to SKILL.md
description: Patch to /Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md
resource: agentmemory://observation/obs_mtda1daz_98c4667d911d
tags: ["Electron app.asar", "ConnectionSwitcher", "degraded boot", "AX tree", "Hermes desktop", "file_edit"]
timestamp: 2026-08-28T18:20:18.200852+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

A patch inserted three troubleshooting sections into the Hermes desktop skill documentation, covering Electron app.asar caching behavior, a ConnectionSwitcher visibility guard that trips during degraded boot, and the "Resume failed — session not found" banner artifact. The edit preserves the original profile-notifications paragraph while appending diagnostic guidance and a verification procedure involving asar grep, AX tree capture, and a full user relaunch.

## Facts
- Edited /Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md via patch mode replace
- Added note: app.asar edits are invisible to a running Hermes Electron instance until full Quit (Cmd+Q) + relaunch; asar is read into memory at launch
- Added note: ConnectionSwitcher guard `if (connections.length <= 1) return null` hides gateway switcher during degraded boot when registry is unpopulated
- Added note: "Resume failed — session not found" is a degraded-boot artifact from force-kill or no resumable session, overlaying the top of the sidebar
- Verification order: grep asar for marker, capture AX tree via computer_use SOM, have user do full Quit + relaunch
- Lint status skipped: no linter for .md files

## Concepts
- Electron app.asar
- ConnectionSwitcher
- degraded boot
- AX tree
- Hermes desktop

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md`

_Importance: 5 · Confidence: 1_
