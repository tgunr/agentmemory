---
type: discovery
title: Skill Discovery: hermes-desktop
description: Detailed technical documentation for Hermes Desktop development
resource: agentmemory://observation/obs_mxly3p1v_75dd32a7d25a
tags: ["Electron app architecture", "React + Vite", "JSON-RPC over WebSocket", "ASAR packaging", "slash command system", "discovery"]
timestamp: 2026-12-13T14:34:56.275261+00:00
source: agentmemory
session_id: 20261213_083339_3e7163
importance: 6
confidence: 1
---
# Summary

The agent retrieved the documentation for the `hermes-desktop` skill. This provides critical context on the architecture (Electron/React/Vite/Python), development workflows for shipping renderer fixes without full rebuilds, and specific pitfalls regarding the ASAR packaging system.

## Facts
- Hermes Desktop is an Electron app located in `hermes-agent/apps/desktop`.
- The renderer uses React + Vite and is bundled into `app.asar`.
- A Python `serve`/`gateway` child process provides the JSON-RPC backend via WebSocket.
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`.
- Quick renderer fixes require rebuilding the bundle and repacking `app.asar` via `npx @electron/asar`.
- A common pitfall exists where `app.asar.unpacked/dist` shadows the contents of `app.asar`; both must be updated for changes to take effect.

## Concepts
- Electron app architecture
- React + Vite
- JSON-RPC over WebSocket
- ASAR packaging
- slash command system

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 6 · Confidence: 1_
