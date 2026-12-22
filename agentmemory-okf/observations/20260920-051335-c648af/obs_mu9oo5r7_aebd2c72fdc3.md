---
type: Observation
title: Hermes Desktop Electron app skill details
description: skill_view for hermes-desktop
resource: agentmemory://observation/obs_mu9oo5r7_aebd2c72fdc3
tags: ["Electron app", "asar repack", "WebSocket JSON-RPC gateway", "React + Vite", "desktop slash commands", "observation"]
timestamp: 2026-09-20T10:38:33.759541+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 3
confidence: 1
---
# Summary

The agent viewed the hermes-desktop skill document, which documents building, debugging, and shipping fixes to the Hermes Desktop Electron app. It covers the React + Vite renderer architecture, the WebSocket JSON-RPC gateway, the asar repack shipping procedure without electron-builder, and desktop slash command registration. Key warnings: repacking overwrites the installed app bundle and needs user approval, and plain asar packs are larger but expected.

## Facts
- Source: hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- Backend: Python serve/gateway child providing JSON-RPC over WebSocket
- Quick renderer fix: npm run build, then extract/pack app.asar with npx --yes @electron/asar
- Always back up app.asar before destructive swap; requires explicit user consent
- Plain asar pack is uncompressed (~46 MB) vs electron-builder-compressed (~9 MB); size jump is normal
- On mini.local, npm run dist:mac fails at code-signing for node-pty's pty.node
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)

## Concepts
- Electron app
- asar repack
- WebSocket JSON-RPC gateway
- React + Vite
- desktop slash commands

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 3 · Confidence: 1_
