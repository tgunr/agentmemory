---
type: FileRead
title: Viewed hermes-desktop skill (SKILL.md)
description: Skill covering build/repack/debug/ship workflow for Hermes Desktop Electron app
resource: agentmemory://observation/obs_mv2qbqhc_41d4555f287a
tags: ["Electron app.asar repack", "React Vite renderer build", "WebSocket JSON-RPC gateway", "slash command system", "fileread"]
timestamp: 2026-10-10T18:30:12.425909+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

Read the hermes-desktop skill documentation covering build, repack, debug, and ship workflows for the Hermes Desktop Electron app. It documents the asar repack ship path, mini.local dev-build fast path, and WebSocket gateway-probe technique, plus the slash command system source of truth.

## Facts
- Source lives at hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- Python serve/gateway child provides JSON-RPC backend over WebSocket
- Quick renderer fix: npm run build, then extract/repack app.asar with npx --yes @electron/asar (bare asar often unavailable)
- Always back up app.asar before destructive repack; repack requires explicit user approval
- On mini.local, npm run dist:mac fails at code-signing but asar is already written; /Applications/Hermes.app shares inode with release build
- Slash command source of truth is apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS)
- Plain asar pack produces ~46 MB vs electron-builder's ~9 MB compressed; size jump is normal

## Concepts
- Electron app.asar repack
- React Vite renderer build
- WebSocket JSON-RPC gateway
- slash command system

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
