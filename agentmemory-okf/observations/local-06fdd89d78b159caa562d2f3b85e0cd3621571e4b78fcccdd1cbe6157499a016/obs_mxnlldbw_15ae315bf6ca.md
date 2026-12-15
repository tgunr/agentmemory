---
type: discovery
title: Skill Discovery: hermes-desktop
description: Metadata and operational guide for Hermes Desktop app
resource: agentmemory://observation/obs_mxnlldbw_15ae315bf6ca
tags: ["Electron app architecture", "ASAR packaging", "JSON-RPC via WebSocket", "React + Vite renderer", "desktop slash commands", "discovery"]
timestamp: 2026-12-14T18:20:18.236357+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the `hermes-desktop` skill. This provides critical context on the app's architecture (Electron/React/Python), debugging procedures for UI anomalies, and the specific workflow for hot-patching the `app.asar` file without a full rebuild.

## Facts
- Hermes Desktop is an Electron app located at `hermes-agent/apps/desktop`
- Renderer uses React + Vite, bundled into `app.asar` (inside `dist/`)
- Python `serve`/`gateway` child provides JSON-RPC backend via WebSocket
- Quick renderer fixes require repacking `app.asar` and potentially updating `app.asar.unpacked/dist`
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`

## Concepts
- Electron app architecture
- ASAR packaging
- JSON-RPC via WebSocket
- React + Vite renderer
- desktop slash commands

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
