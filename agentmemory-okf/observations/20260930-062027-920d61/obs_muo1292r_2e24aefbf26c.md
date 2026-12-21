---
type: Observation
title: Viewed hermes-desktop skill documentation
description: skill_view tool returned skill content for debugging/shipping Hermes Desktop Electron app
resource: agentmemory://observation/obs_muo1292r_2e24aefbf26c
tags: ["Electron app asar repack", "React + Vite renderer", "JSON-RPC over WebSocket", "desktop-slash-commands.ts", "Hermes Desktop", "observation"]
timestamp: 2026-09-30T11:34:13.104765+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The agent retrieved the hermes-desktop skill, which documents how to debug and ship fixes to the Hermes Desktop Electron app without a full electron-builder run. Key details include the React+Vite renderer structure, the Python JSON-RPC WebSocket gateway, the slash command spec file location, and the asar extract/repack/pack workflow with warnings about destructive swaps and code-signing failures on mini.local.

## Facts
- Skill name: hermes-desktop; covers building, repacking, debugging, and shipping fixes to the Hermes Desktop Electron app in hermes-agent/apps/desktop
- Renderer is React + Vite bundled into app.asar → dist/; backend is a Python serve/gateway child providing JSON-RPC over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick renderer fix flow: npm run build, extract app.asar with npx --yes @electron/asar, replace dist/, repack and atomic swap the asar
- asar repack overwrites the installed app bundle and requires explicit user approval before running
- Plain asar pack is uncompressed (~46 MB) vs electron-builder-compressed (~9 MB); size jump is normal
- On mini.local rolling dev build, npm run dist:mac fails at code-signing stage for node-pty's prebuilt pty.node, but app.asar is already written to release/

## Concepts
- Electron app asar repack
- React + Vite renderer
- JSON-RPC over WebSocket
- desktop-slash-commands.ts
- Hermes Desktop

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`
- `app.asar`
- `dist/`

_Importance: 5 · Confidence: 1_
