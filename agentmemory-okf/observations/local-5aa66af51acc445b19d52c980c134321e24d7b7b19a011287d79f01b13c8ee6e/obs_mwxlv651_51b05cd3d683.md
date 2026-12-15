---
type: discovery
title: Skill Discovery: hermes-desktop
description: Loaded documentation for Hermes Desktop development and debugging
resource: agentmemory://observation/obs_mwxlv651_51b05cd3d683
tags: ["Electron", "React + Vite", "JSON-RPC", "WebSocket", "ASAR packaging", "slash commands", "discovery"]
timestamp: 2026-11-26T13:45:54.901469+00:00
source: agentmemory
session_id: local-5aa66af51acc445b19d52c980c134321e24d7b7b19a011287d79f01b13c8ee6e
importance: 6
confidence: 1
---
# Summary

The agent retrieved the technical specification for the `hermes-desktop` skill. This provides critical context on the architecture (Electron/React/Python), debugging workflows for UI anomalies, and the specific manual process required to hot-patch the running application's asar archive.

## Facts
- Hermes Desktop is an Electron app located at `hermes-agent/apps/desktop`
- Renderer uses React + Vite, bundled into `app.asar` → `dist/`
- Backend is a Python `serve`/`gateway` child providing JSON-RPC via WebSocket
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`
- Quick renderer fixes require extracting, replacing `dist/`, and repacking `app.asar`
- Critical pitfall: updating `app.asar` alone may fail if `app.asar.unpacked/dist` exists and shadows it

## Concepts
- Electron
- React + Vite
- JSON-RPC
- WebSocket
- ASAR packaging
- slash commands

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 6 · Confidence: 1_
