---
type: discovery
title: Hermes Desktop Electron app skill documentation
description: skill_view for hermes-desktop
resource: agentmemory://observation/obs_mtdb4bhs_ad42e3ab88d9
tags: ["Electron app", "asar repack", "React + Vite", "WebSocket gateway", "JSON-RPC", "Hermes Desktop", "desktop-slash-commands", "discovery"]
timestamp: 2026-08-28T18:50:35.436534+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the hermes-desktop skill documentation, covering how to build, repack, debug, and ship fixes to the Hermes Desktop Electron app. It describes the React + Vite renderer architecture, the Python WebSocket gateway backend, slash command specs, and the asar extract/repack procedure for shipping renderer fixes without a full electron-builder run.

## Facts
- Source: hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- Backend: Python serve/gateway child providing JSON-RPC over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick renderer fix: npm run build, extract app.asar via npx --yes @electron/asar, replace dist/, pack and atomically swap
- Plain asar pack is uncompressed (~46 MB) vs electron-builder compressed (~9 MB); size jump is normal
- asar repack overwrites installed app bundle and requires explicit user consent before running
- mini.local rolling dev build: npm run dist:mac fails at code-signing stage due to node-pty pty.node

## Concepts
- Electron app
- asar repack
- React + Vite
- WebSocket gateway
- JSON-RPC
- Hermes Desktop
- desktop-slash-commands

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
