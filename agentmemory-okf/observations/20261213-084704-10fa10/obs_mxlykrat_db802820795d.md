---
type: discovery
title: Skill Discovery: hermes-desktop
description: Overview of Hermes Desktop architecture and deployment workflows
resource: agentmemory://observation/obs_mxlykrat_db802820795d
tags: ["Electron app architecture", "ASAR packaging", "JSON-RPC over WebSocket", "React + Vite renderer", "hot-patching renderer", "discovery"]
timestamp: 2026-12-13T14:48:12.341674+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the `hermes-desktop` skill. This provides critical architectural context regarding the Electron/React/Python stack and specific manual deployment procedures for hot-patching the renderer.

## Facts
- Hermes Desktop is an Electron app located in `hermes-agent/apps/desktop`.
- The renderer uses React + Vite, which is bundled into `app.asar` within the `dist/` directory.
- A Python-based `serve`/`gateway` child process provides a JSON-RPC backend via WebSocket.
- Quick renderer fixes can be applied by rebuilding `dist/` and repacking `app.asar` using `@electron/asar` to avoid slow `electron-builder` runs.
- A common pitfall exists where updating `app.asar` alone fails to reflect changes if `app.asar.unpacked/dist` is also being used by the app.
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`.

## Concepts
- Electron app architecture
- ASAR packaging
- JSON-RPC over WebSocket
- React + Vite renderer
- hot-patching renderer

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
