---
type: CommandRun
title: Inspected desktop app package.json build and pack scripts
description: Filtered npm scripts matching pack|build|mac|electron|asar|dist
resource: agentmemory://observation/obs_mtd5r101_c930fd94eb58
tags: ["Electron", "npm scripts", "desktop app packaging", "electron-builder", "commandrun"]
timestamp: 2026-08-28T16:20:17.229428+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

Inspected the Hermes desktop package.json to understand the build and packaging pipeline. The project uses Electron with Vite for the renderer, a custom main-process bundler, and electron-builder for cross-platform distribution. This reveals how the desktop app is compiled, staged, and packaged for release across macOS, Windows, and Linux.

## Facts
- Command executed in $HOME/.hermes/hermes-agent/apps/desktop
- build script runs: assert-root-install, write-build-stamp, vite build, bundle-electron-main, stage-native-deps
- pack = build + builder --dir --publish never; dist = build + builder
- Platform dist scripts: dist:mac, dist:mac:dmg, dist:mac:zip, dist:win, dist:win:msi, dist:win:nsis, dist:linux (AppImage deb rpm)
- prebuilder patches electron-builder mac binary; builder runs run-electron-builder.mjs with 16GB heap
- dev:electron bundles main via scripts/bundle-electron-main.mjs then launches electron against dev server

## Concepts
- Electron
- npm scripts
- desktop app packaging
- electron-builder

## Files
- `$HOME/.hermes/hermes-agent/apps/desktop/package.json`

_Importance: 5 · Confidence: 1_
