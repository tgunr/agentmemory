---
type: CommandRun
title: Verify installed Hermes asar and relaunch app
description: Pop-up trigger missing from installed asar; app launched successfully
resource: agentmemory://observation/obs_mtd65aw0_2aed81de9ff3
tags: ["asar verification", "app relaunch", "Electron packaging", "commandrun"]
timestamp: 2026-08-28T16:31:23.229896+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 6
confidence: 1
---
# Summary

The verification found that the installed asar still lacks the expected iconOnly pop-up trigger, while the status-bar gateway widget has been removed. Hermes was relaunched successfully with main PID 56977, but the failed pop-up change needs follow-up.

## Facts
- Extracted /Applications/Hermes.app/Contents/Resources/app.asar to /tmp/asar-verify
- grep for "iconOnly" in /tmp/asar-verify/assets returned no match
- Result reported "MISSING - swap failed" for the pop-up change
- grep for "gateway-switcher" in /tmp/asar-verify/assets returned no match
- Result reported "status-bar gateway widget removed"
- Relaunched /Applications/Hermes.app
- Main app PID identified as 56977
- Launch reported "LAUNCH OK"

## Concepts
- asar verification
- app relaunch
- Electron packaging

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/tmp/asar-verify/assets`

_Importance: 6 · Confidence: 1_
