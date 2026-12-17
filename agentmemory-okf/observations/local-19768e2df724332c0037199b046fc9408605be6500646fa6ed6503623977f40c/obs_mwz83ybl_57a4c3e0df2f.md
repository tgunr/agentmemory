---
type: discovery
title: Skill Discovery: hermes-desktop
description: Context for building, debugging, and shipping the Hermes Desktop Electron app
resource: agentmemory://observation/obs_mwz83ybl_57a4c3e0df2f
tags: ["Electron app architecture", "ASAR packaging", "JSON-RPC over WebSocket", "React + Vite renderer", "slash command system", "discovery"]
timestamp: 2026-11-27T16:56:22.401354+00:00
source: agentmemory
session_id: local-19768e2df724332c0037199b046fc9408605be6500646fa6ed6503623977f40c
importance: 6
confidence: 1
---
# Summary

The agent loaded the 'hermes-desktop' skill documentation. This provides essential architectural details, debugging workflows for the Electron renderer, and the specific procedure for hot-patching the application by repacking the ASAR archive.

## Facts
- Hermes Desktop is an Electron app located at `hermes-agent/apps/desktop`
- The renderer uses React + Vite, bundled into `app.asar` (found in `dist/` during build)
- A Python `serve`/`gateway` child process provides a JSON-RPC backend over WebSocket
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts` via `DESKTOP_COMMAND_SPECS`
- Quick renderer fixes require rebuilding the bundle and repacking `app.asar` using `@electron/asar`
- Crucial pitfall: Updating `app.asar` alone may fail if files are also in `app.asar.unpacked/dist`

## Concepts
- Electron app architecture
- ASAR packaging
- JSON-RPC over WebSocket
- React + Vite renderer
- slash command system

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 6 · Confidence: 1_
