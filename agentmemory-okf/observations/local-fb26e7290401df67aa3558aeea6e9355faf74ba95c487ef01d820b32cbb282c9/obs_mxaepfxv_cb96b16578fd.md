---
type: Observation
title: Loaded hermes-desktop skill for Electron app build/ship/debug
description: Skill v1.2.0 by Hermes Agent; source at hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mxaepfxv_cb96b16578fd
tags: ["Electron app", "app.asar packaging", "app.asar.unpacked dist", "React and Vite renderer", "JSON-RPC over WebSocket", "@electron/asar extract and pack", "electron-builder", "desktop slash commands", "observation"]
timestamp: 2026-12-05T12:46:30.643461+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 3
confidence: 1
---
# Summary

The agent loaded the hermes-desktop skill to understand how to build, ship, and debug the Electron desktop app. Key guidance covers a fast renderer rebuild-and-repack workflow plus a major pitfall about unpacked dist resources shadowing app.asar changes. This matters for diagnosing UI issues and deploying fixes without a slow full electron-builder run.

## Facts
- Hermes Desktop is an Electron app; source at hermes-agent/apps/desktop, renderer is React + Vite bundled into app.asar and dist/, with a Python serve/gateway child providing JSON-RPC backend over WebSocket.
- To ship a renderer fix without electron-builder: cd hermes-agent/apps/desktop, run npm run build (tsc -b and vite build to dist/), then extract /Applications/Hermes.app/Contents/Resources/app.asar with npx --yes @electron/asar, replace dist, repack, and atomically swap the asar after backing it up with a timestamped .bak.
- as ar is often not installed globally; use npx --yes @electron/asar (extract/pack/list) as the reliable fallback instead of a bare asar command.
- Critical pitfall: repacking app.asar alone ships nothing on an electron-builder install because --dir/pack marks dist/** as unpacked, so the app reads Contents/Resources/app.asar.unpacked/dist and a fresh dist packed inside app.asar is shadowed; must update both and compare chunk names, not just a marker string.
- Desktop slash command source of truth is apps/desktop/src/lib/desktop-slash-commands.ts containing the DESKTOP_COMMAND_SPECS table.
- When a UI anomaly is described without naming the app, confirm the surface first: Hermes Desktop (apps/desktop/...), Hermes WebUI (static/*.js plus static/style.css), or AgentMemory viewer at http://localhost:3113, to avoid fixing the wrong repo.

## Concepts
- Electron app
- app.asar packaging
- app.asar.unpacked dist
- React and Vite renderer
- JSON-RPC over WebSocket
- @electron/asar extract and pack
- electron-builder
- desktop slash commands

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 3 · Confidence: 1_
