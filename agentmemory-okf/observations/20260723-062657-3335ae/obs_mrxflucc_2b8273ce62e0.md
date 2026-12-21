---
type: CommandRun
title: Listed Electron ASAR contents for Hermes.app
description: Inspected /Applications/Hermes.app/Contents/Resources/app.asar with @electron/asar
resource: agentmemory://observation/obs_mrxflucc_2b8273ce62e0
tags: ["Electron ASAR archive", "app.asar file listing", "commandrun"]
timestamp: 2026-07-23T11:32:10.329344+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 3
confidence: 1
---
# Summary

Ran @electron/asar to list contents of the Hermes Electron app archive, filtering for session-related files and asset bundles. Found the main renderer bundle index-CABiVDhd.js plus session management files under /electron, including session-windows.cjs and its test file.

## Facts
- Command: ASAR=/Applications/Hermes.app/Contents/Resources/app.asar; npx --yes @electron/asar list "$ASAR" | grep -E 'profile-switcher|styles-.*\.css|index-.*\.js|session' | head -30
- Matched files: /dist/assets/index-CABiVDhd.js, /electron/oauth-session-request.test.cjs, /electron/session-windows.cjs, /electron/session-windows.test.cjs
- Exit code: 0, no errors

## Concepts
- Electron ASAR archive
- app.asar file listing

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 3 · Confidence: 1_
