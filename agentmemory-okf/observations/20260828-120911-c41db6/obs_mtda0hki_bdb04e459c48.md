---
type: discovery
title: Hermes Desktop skill: build/repack/debug Electron app
description: Skill content loaded for Hermes Desktop (apps/desktop) development workflow
resource: agentmemory://observation/obs_mtda0hki_bdb04e459c48
tags: ["Electron asar repack", "React Vite renderer build", "WebSocket gateway probe", "Desktop slash commands", "discovery"]
timestamp: 2026-08-28T18:19:37.071367+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 6
confidence: 1
---
# Summary

Loaded the hermes-desktop skill covering build, repack, debug, and ship workflows for the Hermes Desktop Electron app. Documents the asar repack ship path (backup, extract, replace dist, pack, atomic swap) and WebSocket gateway-probe technique for introspecting live data. The repack path requires explicit user consent due to destructive overwrite of installed app bundle.

## Facts
- Source location: hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- Backend is a Python serve/gateway child providing JSON-RPC over WebSocket
- Quick renderer fix: npm run build, then extract app.asar, replace dist/, repack, atomic swap
- Use npx --yes @electron/asar (extract/pack/list) since asar may not be globally installed
- Asar repack requires user approval; old ~9MB compressed becomes ~46MB uncompressed (normal)
- Verify with npx @electron/asar list "$ASAR" | grep dist/assets/index-
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS)

## Concepts
- Electron asar repack
- React Vite renderer build
- WebSocket gateway probe
- Desktop slash commands

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 6 · Confidence: 1_
