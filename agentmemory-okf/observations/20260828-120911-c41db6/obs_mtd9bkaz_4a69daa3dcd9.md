---
type: CommandRun
title: Desktop build succeeded but mac dist failed
description: npm run build passed; npm run dist:mac exited 1
resource: agentmemory://observation/obs_mtd9bkaz_4a69daa3dcd9
tags: ["Electron builder packaging", "Vite build", "commandrun"]
timestamp: 2026-08-28T18:00:14.216673+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 6
confidence: 1
---
# Summary

The Vite production build succeeded, but the electron-builder mac packaging step failed. The asar extraction still found iconOnly in a previously built bundle, so the current build artifact may not yet reflect the latest changes.

## Facts
- vite build completed successfully (exit code 0) and dist assets present
- npm run dist:mac failed with exit code 1
- npm error: command sh -c npm run build && npm run builder -- --mac failed
- Extracted app.asar from release/mac-arm64/Hermes.app and confirmed "iconOnly" string present in dist/assets/index-DYn7KFR8.js

## Concepts
- Electron builder packaging
- Vite build

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 6 · Confidence: 1_
