---
type: discovery
title: Skill Loaded: hermes-desktop
description: Overview of Hermes Desktop Electron app development and deployment
resource: agentmemory://observation/obs_mtf2xk7k_d1255d44d467
tags: ["Electron app development", "asar repack", "JSON-RPC over WebSocket", "React + Vite", "desktop slash commands", "discovery"]
timestamp: 2026-08-30T00:36:55.563387+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

The user loaded the `hermes-desktop` skill, which provides technical documentation for debugging, building, and shipping fixes to the Electron-based desktop application. It details how to distinguish between the Desktop, WebUI, and AgentMemory viewer, and provides a specific workflow for hot-patching the `app.asar` file without a full rebuild.

## Facts
- Source location: `hermes-agent/apps/desktop`
- Renderer stack: React + Vite (bundled into `app.asar`)
- Backend: Python `serve`/`gateway` child providing JSON-RPC via WebSocket
- Slash command definitions are in `apps/desktop/src/lib/desktop-slash-commands.ts`
- Fast-fix method involves extracting, updating `dist/`, and repacking `app.asar` using `@electron/asar`

## Concepts
- Electron app development
- asar repack
- JSON-RPC over WebSocket
- React + Vite
- desktop slash commands

## Files
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
