---
type: subagent
title: Viewed hermes-desktop skill documentation
description: skill_view retrieved the hermes-desktop skill definition
resource: agentmemory://observation/obs_mvuh6ewy_352e5abc4f3c
tags: ["Electron app asar repacking", "Hermes Desktop", "WebSocket JSON-RPC gateway", "React Vite renderer", "desktop slash commands", "subagent"]
timestamp: 2026-10-30T04:31:40.538369+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

The agent retrieved the hermes-desktop skill documentation via skill_view. This skill covers debugging desktop UI bugs, building/repacking the Electron renderer without electron-builder, the asar repack ship path, and WebSocket gateway introspection. It also documents the desktop slash command system and the destructive app.asar swap procedure requiring explicit user consent.

## Facts
- Skill name: hermes-desktop
- Description: Build, repack, debug, and ship fixes to the Hermes Desktop Electron app (apps/desktop)
- Source path: hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- Backend: Python serve/gateway child process providing JSON-RPC over WebSocket
- Quick fix path: npm run build, extract app.asar with @electron/asar, replace dist/, repack, atomic swap (requires user approval)
- Plain asar pack produces uncompressed ~46 MB app.asar vs original compressed ~9 MB; size jump is normal
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Covers WebSocket gateway-probe technique for introspecting live data the desktop receives

## Concepts
- Electron app asar repacking
- Hermes Desktop
- WebSocket JSON-RPC gateway
- React Vite renderer
- desktop slash commands

## Files
- `hermes-agent/apps/desktop`

_Importance: 4 · Confidence: 1_
