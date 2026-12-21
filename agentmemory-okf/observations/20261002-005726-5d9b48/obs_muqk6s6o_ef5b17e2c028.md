---
type: discovery
title: hermes-desktop skill viewed
description: Skill documentation for Hermes Desktop Electron app
resource: agentmemory://observation/obs_muqk6s6o_ef5b17e2c028
tags: ["Electron app", "asar repack", "React + Vite", "WebSocket gateway", "JSON-RPC", "slash commands", "discovery"]
timestamp: 2026-10-02T06:05:09.548750+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-desktop skill documentation covering how to build, repack, debug, and ship fixes to the Hermes Desktop Electron app. The skill details the renderer tech stack (React + Vite), the WebSocket JSON-RPC gateway backend, the slash command system location, and the asar repack ship path without electron-builder. It also warns that the asar repack is destructive and requires user approval, and that mini.local dev builds fail at code-signing due to node-pty.

## Facts
- Skill name: hermes-desktop
- Source: hermes-agent/apps/desktop
- Renderer: React + Vite bundled into app.asar → dist/
- Backend: Python serve/gateway child providing JSON-RPC over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick ship path: npm run build → extract app.asar → replace dist/ → pack → atomic swap
- Plain asar pack is uncompressed (~46 MB) vs electron-builder compressed (~9 MB), size jump is normal
- asar repack overwrites installed app bundle and requires explicit user consent before running
- mini.local dev build npm run dist:mac fails at code-signing stage due to node-pty prebuilt pty.node
- Use npx --yes @electron/asar for extract/pack/list rather than bare asar command

## Concepts
- Electron app
- asar repack
- React + Vite
- WebSocket gateway
- JSON-RPC
- slash commands

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
