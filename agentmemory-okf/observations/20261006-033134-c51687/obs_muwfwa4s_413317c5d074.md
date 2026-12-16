---
type: discovery
title: Skill Discovery: hermes-desktop
description: Information on building, debugging, and shipping the Hermes Desktop Electron app
resource: agentmemory://observation/obs_muwfwa4s_413317c5d074
tags: ["Electron app architecture", "ASAR repack", "JSON-RPC over WebSocket", "React + Vite renderer", "slash command system", "discovery"]
timestamp: 2026-10-06T08:51:38.185472+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 5
confidence: 1
---
# Summary

The `hermes-desktop` skill was loaded, providing technical details on the Electron application's architecture. This includes how to debug UI issues, how the WebSocket gateway works, and a specific manual workflow for repacking the asar file to ship renderer fixes quickly.

## Facts
- Hermes Desktop is an Electron app located in `apps/desktop`.
- The renderer uses React + Vite, bundled into `app.asar` within the `dist/` directory.
- A Python-based `serve`/`gateway` child process provides a JSON-RPC backend via WebSockets.
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts` via the `DESKTOP_COMMAND_SPECS` table.
- Quick renderer fixes can be shipped by manually rebuilding the bundle and repacking the `app.asar` using `@electron/asar` to avoid slow `electron-builder` runs.

## Concepts
- Electron app architecture
- ASAR repack
- JSON-RPC over WebSocket
- React + Vite renderer
- slash command system

## Files
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
