---
type: discovery
title: Viewed hermes-desktop skill documentation
description: skill_view tool returned details for the hermes-desktop skill
resource: agentmemory://observation/obs_mtd6sq7o_e7449c85f8d4
tags: ["Electron app asar repacking", "React + Vite renderer", "WebSocket JSON-RPC gateway", "Hermes Desktop", "desktop-slash-commands", "discovery"]
timestamp: 2026-08-28T16:49:36.176530+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 3
confidence: 1
---
# Summary

The agent viewed the hermes-desktop skill definition, which documents how to debug and ship fixes to the Hermes Desktop Electron app. Key details include the React+Vite renderer bundled in app.asar, the Python JSON-RPC WebSocket gateway, the slash-command spec file location, the asar repack procedure requiring user consent, and how to introspect the live gateway for data bugs.

## Facts
- Skill name: hermes-desktop; covers building, repacking, debugging, and shipping fixes to the Hermes Desktop Electron app at hermes-agent/apps/desktop
- Renderer is React + Vite bundled into app.asar → dist/; Python serve/gateway child provides JSON-RPC backend over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick renderer fix flow: npm run build, then extract installed app.asar with npx --yes @electron/asar, replace dist/, repack, and atomic-swap the asar
- asar repack overwrites the installed app bundle and requires explicit user consent before running
- Plain asar pack produces ~46 MB uncompressed vs electron-builder-compressed ~9 MB; this size jump is normal
- Live gateway introspection: query WebSocket JSON-RPC directly for projects.tree / projects.project_sessions to see what the app actually receives

## Concepts
- Electron app asar repacking
- React + Vite renderer
- WebSocket JSON-RPC gateway
- Hermes Desktop
- desktop-slash-commands

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 3 · Confidence: 1_
