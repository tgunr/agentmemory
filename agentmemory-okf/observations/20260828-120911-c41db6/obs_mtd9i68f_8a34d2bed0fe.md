---
type: discovery
title: hermes-desktop skill: build/repack/debug Electron app at apps/desktop
description: Renderer is React+Vite in app.asar; Python gateway child serves JSON-RPC over WebSocket
resource: agentmemory://observation/obs_mtd9i68f_8a34d2bed0fe
tags: ["Electron asar repack", "React Vite renderer", "JSON-RPC WebSocket gateway", "slash commands", "desktop UI debugging", "discovery"]
timestamp: 2026-08-28T18:05:22.571248+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

Loaded the hermes-desktop skill documenting how to build, repack, debug, and ship fixes to the Hermes Desktop Electron app. It covers the asar repack ship path (without full electron-builder), the WebSocket gateway-probe technique, slash command system, and distinguishing desktop from WebUI/AgentMemory surfaces.

## Facts
- Source lives at hermes-agent/apps/desktop; renderer bundled into app.asar → dist/
- Backend is a Python serve/gateway child providing JSON-RPC over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick ship path: npm run build, back up app.asar, extract with npx --yes @electron/asar, replace dist/, repack, atomic swap
- asar is often not global; use npx --yes @electron/asar (extract/pack/list)
- Plain asar pack is uncompressed (~46 MB) vs electron-builder-compressed (~9 MB); size jump is normal
- Asar repack overwrites installed app bundle and requires explicit user approval before destructive swap
- On mini.local dev build, npm run dist:mac fails at final code-signing (node-pty pty.node) but app.asar is already written to release/
- Confirm UI surface before fixing: Hermes Desktop sidebar/renderer, Hermes WebUI (static/*.js + static/style.css), or AgentMemory viewer (localhost:3113)

## Concepts
- Electron asar repack
- React Vite renderer
- JSON-RPC WebSocket gateway
- slash commands
- desktop UI debugging

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`
- `/Applications/Hermes.app/Contents/Resources/app.asar`

_Importance: 5 · Confidence: 1_
