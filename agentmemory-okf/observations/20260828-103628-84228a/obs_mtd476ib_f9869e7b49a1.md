---
type: discovery
title: Hermes Desktop skill: asar repack ship path and gateway introspection
description: Loaded skill covering build, repack, debug, and ship workflow for apps/desktop
resource: agentmemory://observation/obs_mtd476ib_f9869e7b49a1
tags: ["Electron asar repack", "WebSocket JSON-RPC gateway introspection", "React Vite renderer bundling", "desktop slash commands", "discovery"]
timestamp: 2026-08-28T15:36:51.632452+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 7
confidence: 1
---
# Summary

Loaded the hermes-desktop skill, which documents the asar repack ship path for renderer fixes without full electron-builder, plus WebSocket gateway-probe technique for data bugs. The skill emphasizes backing up app.asar, getting user consent before destructive swap, and distinguishing between three UI surfaces before fixing.

## Facts
- Renderer is React + Vite bundled into app.asar → dist/; Python serve/gateway child provides JSON-RPC backend over WebSocket
- Quick ship path: npm run build, then extract app.asar, replace dist/, repack with npx @electron/asar, atomic swap into /Applications/Hermes.app/Contents/Resources/app.asar
- Always back up app.asar before repack; destructive swap requires explicit user approval
- Plain asar pack is uncompressed (~46 MB) vs electron-builder-compressed original (~9 MB); size jump is normal
- Verify repack with npx @electron/asar list "$ASAR" | grep dist/assets/index-
- Live gateway can be introspected directly via WebSocket JSON-RPC to see actual projects.tree / projects.project_sessions data
- Slash command source of truth is apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Surface disambiguation needed: Hermes Desktop (apps/desktop), Hermes WebUI (static/*.js), AgentMemory viewer (localhost:3113)

## Concepts
- Electron asar repack
- WebSocket JSON-RPC gateway introspection
- React Vite renderer bundling
- desktop slash commands

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 7 · Confidence: 1_
