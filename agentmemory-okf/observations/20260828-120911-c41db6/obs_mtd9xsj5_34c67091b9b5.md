---
type: CommandRun
title: Desktop build OK, dist:mac failed, asar contains Gateway string
description: Build and packaging check for Hermes desktop app in /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mtd9xsj5_34c67091b9b5
tags: ["Electron builder mac distribution", "Vite build", "asar extraction", "app bundle asset inspection", "commandrun"]
timestamp: 2026-08-28T18:17:31.310993+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 6
confidence: 1
---
# Summary

The agent ran a Vite build followed by mac distribution packaging for the Hermes desktop app. The web build succeeded, but the dist:mac step failed, so packaging did not complete. A separate check extracted the installed app.asar and confirmed the Gateway string exists in its bundled assets.

## Facts
- npm run build exited 0; /tmp/hb-g3.log confirmed dist/index.html and assets present via assert-dist-built check
- npm run dist:mac exited 1 with "npm error command failed" from the chain sh -c npm run build and npm run builder -- --mac
- app.asar extracted successfully to /tmp/asg from /Applications/Hermes.app/Contents/Resources/app.asar
- grep found "Gateway:" in /tmp/asg/dist/assets/connections-CsCHCY-W.js, so the string is present in the installed app bundle

## Concepts
- Electron builder mac distribution
- Vite build
- asar extraction
- app bundle asset inspection

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`
- `/tmp/hb-g3.log`
- `/tmp/hb-d3.log`
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/tmp/asg/dist/assets/connections-CsCHCY-W.js`

_Importance: 6 · Confidence: 1_
