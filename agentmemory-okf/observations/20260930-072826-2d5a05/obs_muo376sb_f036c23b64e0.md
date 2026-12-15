---
type: discovery
title: Skill Discovery: hermes-desktop
description: Overview of Hermes Desktop Electron app development and debugging
resource: agentmemory://observation/obs_muo376sb_f036c23b64e0
tags: ["Electron app development", "asar repack", "JSON-RPC over WebSocket", "React + Vite renderer", "slash command system", "discovery"]
timestamp: 2026-09-30T12:34:02.645787+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'hermes-desktop' skill, which provides comprehensive documentation on building, debugging, and shipping fixes to the Hermes Electron desktop application. It includes specific workflows for asar repacking and identifying whether UI issues belong to the Desktop, WebUI, or AgentMemory viewer.

## Facts
- Hermes Desktop is an Electron app located in `apps/desktop`.
- The renderer uses React + Vite, bundled into `app.asar`.
- The backend is a Python-based JSON-RPC gateway provided via WebSocket.
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`.
- Quick renderer fixes can be applied by rebuilding the Vite bundle and repacking `app.asar` using `npx @electron/asar`.

## Concepts
- Electron app development
- asar repack
- JSON-RPC over WebSocket
- React + Vite renderer
- slash command system

## Files
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
