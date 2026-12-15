---
type: discovery
title: Skill View: hermes-desktop
description: Documentation for Hermes Desktop Electron app development
resource: agentmemory://observation/obs_muqjwzgj_3030c5f18969
tags: ["Electron app development", "asar repackaging", "React Vite renderer", "JSON-RPC over WebSocket", "slash command system", "discovery"]
timestamp: 2026-10-02T05:57:32.413809+00:00
source: agentmemory
session_id: 20261002_005726_5d9b48
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'hermes-desktop' skill, which provides technical guidance on debugging, building, and shipping fixes to the Electron-based Hermes Desktop app. It includes specific workflows for asar repackaging and differentiating between Desktop, WebUI, and AgentMemory viewer surfaces.

## Facts
- Location: `hermes-agent/apps/desktop`
- Stack: React + Vite (Renderer), Python (JSON-RPC backend via WebSocket)
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`
- Quick-fix method: Rebuild `dist/` and use `npx @electron/asar` to repack `app.asar`
- Repacking `app.asar` requires manual backup and user consent due to destructive overwrite

## Concepts
- Electron app development
- asar repackaging
- React Vite renderer
- JSON-RPC over WebSocket
- slash command system

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
