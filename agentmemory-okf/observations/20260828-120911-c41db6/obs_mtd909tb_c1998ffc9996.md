---
type: CommandRun
title: Extracted Electron asar and found debug strings in production bundle
description: Searched extracted app.asar assets for leftover debug/placeholder markers
resource: agentmemory://observation/obs_mtd909tb_c1998ffc9996
tags: ["asar extraction", "debug strings in production", "Electron app bundle inspection", "commandrun"]
timestamp: 2026-08-28T17:51:27.404826+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 6
confidence: 1
---
# Summary

An asar archive from the Hermes desktop app was extracted and searched for debug strings. Three development-time placeholder/debug markers (GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, NESTED-PLACEHOLDER) were found in the production JavaScript bundle, indicating debug code may have been shipped in the release build.

## Facts
- Command extracted release/mac-arm64/Hermes.app/Contents/Resources/app.asar to /tmp/asarcheck
- Found GW-MOUNT-HERE in /tmp/asarcheck/dist/assets/index-Dq0w29w2.js
- Found TEST-SWITCHER-BUTTON in /tmp/asarcheck/dist/assets/index-Dq0w29w2.js
- Found NESTED-PLACEHOLDER in /tmp/asarcheck/dist/assets/index-Dq0w29w2.js
- Command was auto-approved despite being flagged for delete in root path

## Concepts
- asar extraction
- debug strings in production
- Electron app bundle inspection

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/tmp/asarcheck/dist/assets/index-Dq0w29w2.js`

_Importance: 6 · Confidence: 1_
