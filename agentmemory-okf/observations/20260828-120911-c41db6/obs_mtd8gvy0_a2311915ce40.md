---
type: CommandRun
title: Desktop app build succeeded but mac dist failed
description: Ran in /Users/davec/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mtd8gvy0_a2311915ce40
tags: ["npm run build", "electron mac dist / electron-builder", "asar archive", "commandrun"]
timestamp: 2026-08-28T17:36:22.964463+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The vite build completed successfully, but the macOS distribution build (npm run dist:mac) failed with exit code 1. Because the dist did not produce a valid app.asar, the subsequent attempt to extract and verify GW-MOUNT-HERE in the bundled assets was skipped. This indicates a break in the desktop app release pipeline between building and packaging.

## Facts
- npm run build exited 0 (vite=0), build succeeded
- npm run dist:mac exited 1 (dist=1), mac distribution build failed
- asar extract of /Applications/Hermes.app/Contents/Resources/app.asar failed, output "extract-skip"
- GW-MOUNT verification could not be performed because asar extraction failed
- Build log: /tmp/hb-build2.log; dist log: /tmp/hb-dist2.log

## Concepts
- npm run build
- electron mac dist / electron-builder
- asar archive

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`
- `/tmp/hb-build2.log`
- `/tmp/hb-dist2.log`
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
