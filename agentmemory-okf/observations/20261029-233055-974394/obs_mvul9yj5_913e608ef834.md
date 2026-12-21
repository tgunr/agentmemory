---
type: discovery
title: Viewed hermes-desktop skill documentation
description: skill_view returned full skill content for Hermes Desktop Electron app
resource: agentmemory://observation/obs_mvul9yj5_913e608ef834
tags: ["Electron app", "asar repack", "React + Vite", "JSON-RPC over WebSocket", "desktop slash commands", "gateway-probe", "discovery"]
timestamp: 2026-10-30T06:26:24.394033+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

Viewed the hermes-desktop skill which documents building, repacking, debugging, and shipping fixes to the Hermes Desktop Electron app. The skill covers the React+Vite renderer, Python JSON-RPC WebSocket gateway, asar repack ship path, slash command specs, and the gateway-probe technique for observing live app data.

## Facts
- Skill name: hermes-desktop
- Source: hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- Backend: Python serve/gateway child process providing JSON-RPC over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick renderer fix path: npm run build, then asar extract/pack to replace installed app.asar (atomic swap)
- Plain asar pack produces uncompressed ~46 MB app.asar vs electron-builder compressed ~9 MB; size jump is normal
- Distructive asar repack requires explicit user approval before running
- npx --yes @electron/asar is the reliable fallback when asar is not installed globally
- Covers WebSocket gateway-probe technique for introspecting live gateway data

## Concepts
- Electron app
- asar repack
- React + Vite
- JSON-RPC over WebSocket
- desktop slash commands
- gateway-probe

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 4 · Confidence: 1_
