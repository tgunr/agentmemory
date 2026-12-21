---
type: discovery
title: View hermes-desktop skill documentation
description: Loaded skill context for Hermes Desktop Electron app
resource: agentmemory://observation/obs_mvuhbncm_99db6d3252a1
tags: ["Hermes Desktop", "Electron asar repack", "WebSocket JSON-RPC gateway", "React Vite renderer", "desktop slash commands", "discovery"]
timestamp: 2026-10-30T04:35:44.752266+00:00
source: agentmemory
session_id: 20261029_231630_f90a63
importance: 5
confidence: 1
---
# Summary

The agent loaded the hermes-desktop skill to gain context on the Hermes Desktop Electron app. The skill documents the renderer stack, WebSocket JSON-RPC gateway, slash command specs, and the asar repack ship path, which matters for debugging desktop UI bugs and shipping renderer fixes without a full electron-builder run.

## Facts
- Skill name: hermes-desktop; covers build, repack, debug, and ship fixes to the Hermes Desktop Electron app at hermes-agent/apps/desktop
- Renderer is React + Vite bundled into app.asar → dist/; backend is a Python serve/gateway child process exposing JSON-RPC over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick renderer fix: npm run build, extract app.asar via npx --yes @electron/asar, replace dist/, repack, and atomically swap $ASAR
- Plain asar pack produces uncompressed ~46 MB app.asar vs electron-builder compressed ~9 MB; size jump is normal
- npm run dist:mac on mini.local fails at code-signing stage due to node-pty prebuilt pty.node
- Asar repack overwrites the installed app bundle and requires explicit user approval before running

## Concepts
- Hermes Desktop
- Electron asar repack
- WebSocket JSON-RPC gateway
- React Vite renderer
- desktop slash commands

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
