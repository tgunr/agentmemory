---
type: discovery
title: Hermes Desktop Skill Documentation
description: Overview of Hermes Desktop app architecture and development workflows
resource: agentmemory://observation/obs_mxkrre4x_c0db98047331
tags: ["Electron app architecture", "React + Vite renderer", "JSON-RPC over WebSocket", "ASAR packaging", "slash command system", "discovery"]
timestamp: 2026-12-12T18:49:38.385910+00:00
source: agentmemory
session_id: local-cf11175556aba1ccf9d6c6e71f9a145250618c2a99b7c5f4678afe9cc711be45
importance: 5
confidence: 1
---
# Summary

The user retrieved documentation for the `hermes-desktop` skill. This provides critical architectural details about the Electron/React/Python stack and specific procedures for hot-patching the production build using ASAR tools.

## Facts
- Hermes Desktop is an Electron app located in `hermes-agent/apps/desktop`.
- The renderer uses React + Vite and communicates via WebSocket to a Python `serve`/`gateway` child process.
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`.
- Quickly patching a running app requires extracting, updating, and repacking the `app.asar` file.
- A common pitfall is updating `app.asar` without updating `app.asar.unpacked/dist`, causing old UI assets to persist.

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
