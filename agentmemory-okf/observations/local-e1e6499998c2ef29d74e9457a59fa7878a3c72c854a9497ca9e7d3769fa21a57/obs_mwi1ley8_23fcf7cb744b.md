---
type: FileRead
title: Loaded hermes-desktop skill for Electron app build/debug
description: Skill v1.2.0 covering Hermes Desktop renderer fixes and app.asar repacking
resource: agentmemory://observation/obs_mwi1ley8_23fcf7cb744b
tags: ["Electron app packaging", "app.asar repacking", "React + Vite renderer", "JSON-RPC over WebSocket", "hermes-desktop", "electron-builder unpacked dist", "macOS codesign ad-hoc", "slash command system", "fileread"]
timestamp: 2026-11-15T16:21:54.794116+00:00
source: agentmemory
session_id: local-e1e6499998c2ef29d74e9457a59fa7878a3c72c854a9497ca9e7d3769fa21a57
importance: 6
confidence: 1
---
# Summary

The hermes-desktop skill was loaded to guide building, shipping, and debugging the Hermes Desktop Electron app. It documents the app architecture (React+Vite renderer in app.asar, Python serve/gateway JSON-RPC backend over WebSocket) and a fast workflow for shipping renderer fixes by rebuilding dist and repacking app.asar without electron-builder. It critically warns that electron-builder installs read from app.asar.unpacked/dist, so both copies must be updated and chunk names verified after codesigning.

## Facts
- Skill name: hermes-desktop, version 1.2.0, author Hermes Agent, license MIT, platforms macos and linux
- Source lives at hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- A Python serve/gateway child process provides the JSON-RPC backend the renderer calls over WebSocket
- When to load: debugging desktop UI symptoms (duplicate sidebar entries, wrong counts, stale project tree, zoom not persisting, active-session indicator, empty session list/section for one profile or gateway)
- Must first confirm UI surface: Hermes Desktop sidebar/renderer (apps/desktop/...), Hermes WebUI (static/*.js + static/style.css), or AgentMemory viewer (http://localhost:3113)
- Desktop slash command source of truth is apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick renderer fix: run npm run build (tsc -b && vite build → dist/), back up app.asar at /Applications/Hermes.app/Contents/Resources/app.asar, extract with npx --yes @electron/asar, replace dist, repack, atomic swap
- asar is often not installed globally; use npx --yes @electron/asar extract/pack/list instead of bare asar
- Pitfall: repacking app.asar alone ships nothing on electron-builder installs — dist/** is marked unpacked, so app reads Contents/Resources/app.asar.unpacked/dist and new dist inside app.asar is shadowed
- Symptom of that pitfall: grep finds new marker in app.asar yet relaunched window renders old UI; app.asar.unpacked/dist/assets lists previous chunk names
- Fix: also copy dist/ to app.asar.unpacked/dist (with backup), verify by listing new chunk name, then codesign --force --deep --sign - /Applications/Hermes.app
- kill -9 of main PID may be needed (kill alone ignored when window has open dialog); verify PID changed with pgrep -f "MacOS/[H]ermes$"
- npm run dist:mac rebuilds and repackages everything (slow, writes to dist/ output dir, not the running release/mac-arm64 tree)

## Concepts
- Electron app packaging
- app.asar repacking
- React + Vite renderer
- JSON-RPC over WebSocket
- hermes-desktop
- electron-builder unpacked dist
- macOS codesign ad-hoc
- slash command system

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`
- `/Applications/Hermes.app/Contents/Resources/app.asar`
- `/Applications/Hermes.app/Contents/Resources/app.asar.unpacked/dist`

_Importance: 6 · Confidence: 1_
