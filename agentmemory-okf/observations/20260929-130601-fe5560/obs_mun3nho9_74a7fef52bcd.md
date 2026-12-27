---
type: discovery
title: Hermes Desktop Electron app skill retrieved
description: Build, repack, debug, and ship guidance for apps/desktop
resource: agentmemory://observation/obs_mun3nho9_74a7fef52bcd
tags: ["Electron asar repack", "React Vite renderer", "WebSocket gateway probe", "slash command system", "discovery"]
timestamp: 2026-09-29T19:58:57.075903+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

The loaded skill documents how to build, debug, and ship renderer fixes for the Hermes Desktop Electron app without a full electron-builder run. It emphasizes safe asar repacking with backups and approval, plus the WebSocket gateway-probe technique for inspecting live gateway data.

## Facts
- Skill covers Hermes Desktop (apps/desktop), whose renderer is React + Vite bundled into app.asar under dist/.
- The renderer's JSON-RPC backend is provided by a Python serve/gateway child over WebSocket.
- Quick renderer ship path rebuilds dist/, backs up app.asar, extracts it, swaps dist/, repacks, and atomically replaces the installed bundle.
- Use npx --yes @electron/asar when the global asar binary is unavailable; a plain repack is uncompressed and much larger than the old compressed bundle.
- Destructive asar repack requires explicit user approval before running.
- Slash command definitions live in apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS).

## Concepts
- Electron asar repack
- React Vite renderer
- WebSocket gateway probe
- slash command system

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
