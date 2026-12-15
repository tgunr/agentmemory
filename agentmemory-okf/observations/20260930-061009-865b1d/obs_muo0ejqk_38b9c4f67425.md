---
type: discovery
title: Skill View: hermes-desktop
description: Overview of Hermes Desktop Electron app development and debugging
resource: agentmemory://observation/obs_muo0ejqk_38b9c4f67425
tags: ["Electron app development", "asar repack", "JSON-RPC over WebSocket", "React + Vite renderer", "desktop slash commands", "discovery"]
timestamp: 2026-09-30T11:15:47.177514+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

The `hermes-desktop` skill was loaded, providing documentation for building, debugging, and shipping fixes to the Electron-based desktop application. It includes specific procedures for asar repacking and identifies the architectural split between the React renderer and the Python JSON-RPC gateway.

## Facts
- Hermes Desktop is an Electron app located in `apps/desktop`.
- The renderer is React + Vite, which is bundled into `app.asar` inside the `dist/` directory.
- The backend is a Python `serve`/`gateway` child process providing JSON-RPC over WebSockets.
- Rapidly shipping renderer fixes involves extracting, updating, and repacking `app.asar` using `@electron/asar` via `npx`.
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts` within the `DESKTOP_COMMAND_SPECS` table.
- A size increase in `app.asar` (e.g., 9MB to 46MB) is expected when switching from compressed to uncompressed asar.

## Concepts
- Electron app development
- asar repack
- JSON-RPC over WebSocket
- React + Vite renderer
- desktop slash commands

## Files
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
