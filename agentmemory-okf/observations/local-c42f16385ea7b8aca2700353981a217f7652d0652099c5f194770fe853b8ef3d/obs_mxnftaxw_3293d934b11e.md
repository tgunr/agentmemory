---
type: discovery
title: Skill Discovery: hermes-desktop
description: Documentation for building and debugging the Hermes Desktop Electron app
resource: agentmemory://observation/obs_mxnftaxw_3293d934b11e
tags: ["Electron app architecture", "React + Vite renderer", "JSON-RPC over WebSocket", "ASAR packaging", "slash command system", "discovery"]
timestamp: 2026-12-14T15:38:30.692988+00:00
source: agentmemory
session_id: local-c42f16385ea7b8aca2700353981a217f7652d0652099c5f194770fe853b8ef3d
importance: 5
confidence: 1
---
# Summary

The agent retrieved detailed technical documentation for the 'hermes-desktop' skill. This provides critical context on the application architecture (Electron, React, Vite, Python gateway) and specific workflows for debugging UI issues and deploying hotfixes to the asar package.

## Facts
- Hermes Desktop is an Electron app located at `hermes-agent/apps/desktop`.
- The renderer uses React + Vite, bundled into `app.asar` (or `app.asar.unpacked/dist`).
- A Python `serve`/`gateway` child process provides the JSON-RPC backend via WebSocket.
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`.
- Quick renderer fixes require rebuilding the bundle and repacking `app.asar` using `@electron/asar`.
- A common pitfall involves shadowing `app.asar` content with `app.asar.unpacked/dist`.

## Concepts
- Electron app architecture
- React + Vite renderer
- JSON-RPC over WebSocket
- ASAR packaging
- slash command system

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
