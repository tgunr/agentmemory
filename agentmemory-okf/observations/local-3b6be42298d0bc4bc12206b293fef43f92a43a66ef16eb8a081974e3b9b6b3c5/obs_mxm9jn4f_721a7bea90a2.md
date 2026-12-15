---
type: discovery
title: Skill Discovery: hermes-desktop
description: Detailed documentation for the Hermes Desktop Electron application
resource: agentmemory://observation/obs_mxm9jn4f_721a7bea90a2
tags: ["Electron app architecture", "React + Vite renderer", "JSON-RPC over WebSocket", "ASAR packaging", "slash command system", "discovery"]
timestamp: 2026-12-13T19:55:16.047446+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 6
confidence: 1
---
# Summary

The agent retrieved the 'hermes-desktop' skill documentation. This provides critical architecture details regarding the Electron/React/Python stack and instructions for hot-patching the renderer without a full rebuild.

## Facts
- Hermes Desktop is an Electron app located at `hermes-agent/apps/desktop`
- Renderer uses React + Vite, bundled into `app.asar` (source in `dist/`)
- Backend is a Python `serve`/`gateway` child providing JSON-RPC over WebSocket
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`
- Quick renderer updates require updating both `app.asar` and `app.asar.unpacked/dist` to avoid shadowing issues

## Concepts
- Electron app architecture
- React + Vite renderer
- JSON-RPC over WebSocket
- ASAR packaging
- slash command system

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 6 · Confidence: 1_
