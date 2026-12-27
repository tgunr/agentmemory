---
type: CommandRun
title: Inspected Electron app build artifacts and asar contents
description: Ran terminal in /Users/davec/.hermes/hermes-agent/apps/desktop to check builder-debug.yml, app.asar listing, and unpacked dist directory
resource: agentmemory://observation/obs_mxmar3s8_7fc04ae2b0e3
tags: ["Electron asar", "electron-builder", "app packaging", "arm64 build", "commandrun"]
timestamp: 2026-12-13T20:29:03.848337+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Inspected the built mac-arm64 Hermes Electron app to verify the asar archive contents and unpacked dist directory. Confirmed the renderer index JS and electron-chunk-main are packaged in app.asar, while the unpacked dist holds various electron-chunk chunks and asset directories. The builder-debug.yml shows arm64 file inclusion/exclusion patterns used by electron-builder.

## Facts
- builder-debug.yml arm64 section includes dist/**, package.json, and excludes node_modules, build, release, and various build/config files
- app.asar contains /dist/assets/index-BVtUcgUc.js and /dist/electron-chunk-main-ZA7ON2GV.mjs
- app.asar.unpacked/dist/ contains 67 items including electron-chunk-*.mjs files, assets/, ds-assets/, and .hermes-product
- Command exit code was 0, no errors, duration 2333ms

## Concepts
- Electron asar
- electron-builder
- app packaging
- arm64 build

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/builder-debug.yml`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/`

_Importance: 3 · Confidence: 1_
