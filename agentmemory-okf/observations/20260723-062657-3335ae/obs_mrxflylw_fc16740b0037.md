---
type: CommandRun
title: List dist/ assets inside Hermes.app app.asar
description: Inspected packaged Electron app bundle to enumerate dist asset files
resource: agentmemory://observation/obs_mrxflylw_fc16740b0037
tags: ["Electron app packaging", "ASAR archive", "@electron/asar CLI", "frontend build output (dist/assets)", "hashed asset filenames", "KaTeX font assets", "commandrun"]
timestamp: 2026-07-23T11:32:15.856330+00:00
source: agentmemory
session_id: 20260723_062657_3335ae
importance: 3
confidence: 1
---
# Summary

The agent inspected the packaged Electron Hermes application bundle by extracting and filtering its file listing for dist/ paths. This established that the app's frontend assets are bundled as hashed static files under /dist/assets, useful for locating built files without unpacking the asar.

## Facts
- Command used ASAR=/Applications/Hermes.app/Contents/Resources/app.asar and listed it with npx @electron/asar list, piping output through grep -E 'dist/' and head -30.
- Exit code was 0 with no errors; output contains only /dist/ paths.
- Dist structure includes /dist/apple-touch-icon.png and a /dist/assets/ directory with hashed, content-addressed filenames.
- Asset types observed: woff2 font files (Collapse-Bold-mgICk9-_.woff2, JetBrainsMono-Bold/Italic/Regular, KaTeX font variants) and KaTeX font formats (woff, woff2, ttf) for AMS, Caligraphic, Fraktur, and Main families including Bold/Italic variants.

## Concepts
- Electron app packaging
- ASAR archive
- @electron/asar CLI
- frontend build output (dist/assets)
- hashed asset filenames
- KaTeX font assets

## Files
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/dist/apple-touch-icon.png`
- `/dist/assets/`

_Importance: 3 · Confidence: 1_
