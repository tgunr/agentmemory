---
type: Observation
title: Hermes Desktop skill documentation retrieved
description: skill_view for hermes-desktop Electron app debugging and shipping
resource: agentmemory://observation/obs_mun5bnb4_a6b032bee28c
tags: ["Electron app", "asar repack", "React + Vite", "JSON-RPC over WebSocket", "slash command system", "code-signing", "observation"]
timestamp: 2026-09-29T20:45:43.741900+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 6
confidence: 1
---
# Summary

Viewed the hermes-desktop skill document, which documents how to debug and ship renderer fixes for the Hermes Desktop Electron app without a full electron-builder run. It covers the asar repack technique, WebSocket gateway introspection, slash command specs, and the mini.local dev build code-signing failure with node-pty. This matters for safely modifying desktop UI and understanding the app architecture.

## Facts
- Skill name: hermes-desktop; covers building, repacking, debugging, and shipping fixes to the Hermes Desktop Electron app in hermes-agent/apps/desktop
- Renderer is React + Vite bundled into app.asar → dist/; Python serve/gateway child provides JSON-RPC backend over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick ship path: npm run build, extract app.asar with npx --yes @electron/asar, replace dist/, pack new asar, atomic swap with backup
- Plain asar pack is uncompressed (~46 MB) vs electron-builder compressed (~9 MB); size jump is normal
- On mini.local dev build, npm run dist:mac fails at code-signing stage due to node-pty's prebuilt pty.node
- Asar repack overwrites installed app bundle and requires explicit user consent before running

## Concepts
- Electron app
- asar repack
- React + Vite
- JSON-RPC over WebSocket
- slash command system
- code-signing

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`
- `app.asar`

_Importance: 6 · Confidence: 1_
