---
type: discovery
title: Loaded Hermes Desktop skill with Electron build and repack guidance
description: skill_view for hermes-desktop v1.2.0; documents renderer rebuild and app.asar pitfalls
resource: agentmemory://observation/obs_mwi2mwgi_075d93bf4e9f
tags: ["Electron app packaging", "app.asar", "electron-builder unpacked resources", "React and Vite renderer build", "WebSocket JSON-RPC backend", "desktop slash commands", "Hermes Desktop", "discovery"]
timestamp: 2026-11-15T16:51:03.753359+00:00
source: agentmemory
session_id: local-239b6a373b9f92d4ebaaaf727b1877f6ec9c3a0f72eeba2184fd3243dc426e32
importance: 7
confidence: 1
---
# Summary

The agent loaded the hermes-desktop skill to get guidance on building, shipping, and debugging the Electron app. The skill emphasizes fast renderer repacking but warns that app.asar alone is shadowed by app.asar.unpacked/dist on electron-builder installs, so both must be updated and chunk names compared. These details matter to avoid shipping a stale UI while believing the rebuild succeeded.

## Facts
- Skill is hermes-desktop v1.2.0 by Hermes Agent, MIT license, platforms macos and linux, described as "Build, ship, and debug the Hermes Desktop app."
- Source lives at hermes-agent/apps/desktop; the renderer is React + Vite bundled into app.asar and dist/, while a Python serve/gateway child provides a JSON-RPC backend reached over WebSocket.
- Quick renderer rebuild without electron-builder: cd hermes-agent/apps/desktop, run npm run build (tsc -b and vite build to dist/), then back up the installed app.asar, extract with npx --yes @electron/asar, replace dist, repack, and atomically swap app.asar.
- Repacking app.asar alone ships nothing on an electron-builder install: the app reads Contents/Resources/app.asar.unpacked/dist, so the unpacked dist must also be replaced and new chunk names verified, not just a marker string.
- After replacing both copies, run codesign --force --deep --sign - /Applications/Hermes.app; a kill -9 of the main PID may be needed when a kill is ignored by a window with an open dialog, verified with pgrep -f "MacOS/[H]ermes$" confirming the PID changed.
- npm run dist:mac rebuilds and repackages everything slowly and writes to a dist output directory, not the running release/mac-arm64 tree.
- The source of truth for desktop slash commands is apps/desktop/src/lib/desktop-slash-commands.ts containing the DESKTOP_COMMAND_SPECS table.
- When a UI anomaly is described without naming the app, distinguish Hermes Desktop (apps/desktop renderer), Hermes WebUI (static/*.js plus static/style.css), and AgentMemory viewer at http://localhost:3113 before fixing.

## Concepts
- Electron app packaging
- app.asar
- electron-builder unpacked resources
- React and Vite renderer build
- WebSocket JSON-RPC backend
- desktop slash commands
- Hermes Desktop

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 7 · Confidence: 1_
