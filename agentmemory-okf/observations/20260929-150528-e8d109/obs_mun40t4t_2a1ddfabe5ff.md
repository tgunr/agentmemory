---
type: discovery
title: Viewed hermes-desktop skill documentation
description: skill_view for hermes-desktop Electron app debugging and shipping
resource: agentmemory://observation/obs_mun40t4t_2a1ddfabe5ff
tags: ["Electron app", "asar repack", "WebSocket gateway", "JSON-RPC", "React + Vite", "desktop slash commands", "code signing", "discovery"]
timestamp: 2026-09-29T20:09:18.459140+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 5
confidence: 1
---
# Summary

The agent viewed the hermes-desktop skill, which documents how to build, repack, debug, and ship fixes to the Hermes Desktop Electron app. It covers the React/Vite renderer, Python JSON-RPC WebSocket gateway, slash command specs, and the asar extract/repack workflow for shipping renderer fixes without a full electron-builder run, including warnings about code-signing failures on mini.local and the need for user consent before overwriting the installed app bundle.

## Facts
- Skill name: hermes-desktop; source directory: hermes-agent/apps/desktop
- Renderer is React + Vite bundled into app.asar → dist/; backend is a Python serve/gateway child process providing JSON-RPC over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick renderer fix path: npm run build, extract app.asar with npx --yes @electron/asar, replace dist/, pack back, atomic swap; requires explicit user approval before destructive overwrite
- Plain asar pack is uncompressed (~46 MB) vs electron-builder compressed (~9 MB); size jump is normal
- On mini.local rolling dev build, npm run dist:mac writes app.asar but fails at final code-signing stage due to node-pty prebuilt pty.node

## Concepts
- Electron app
- asar repack
- WebSocket gateway
- JSON-RPC
- React + Vite
- desktop slash commands
- code signing

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`
- `app.asar`
- `dist/`

_Importance: 5 · Confidence: 1_
