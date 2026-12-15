---
type: discovery
title: Skill Discovery: hermes-desktop
description: Detailed documentation for the Hermes Desktop Electron application
resource: agentmemory://observation/obs_mxmtisri_4e27f1c252a7
tags: ["Electron app", "React + Vite", "JSON-RPC", "WebSocket", "ASAR packaging", "slash commands", "discovery"]
timestamp: 2026-12-14T05:14:29.022605+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'hermes-desktop' skill documentation. This provides essential architectural context, development workflows for renderer fixes, and troubleshooting steps for the Electron-based desktop application.

## Facts
- Hermes Desktop is an Electron app located at `hermes-agent/apps/desktop`.
- The renderer uses React + Vite, bundled into `app.asar` and located in `dist/`.
- A Python `serve`/`gateway` child process provides a JSON-RPC backend over WebSocket.
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`.
- A specific manual repacking process for `app.asar` is required for quick renderer fixes without a full `electron-builder` run.
- Critical pitfall: Updating only `app.asar` may be shadowed by `app.asar.unpacked/dist`.

## Concepts
- Electron app
- React + Vite
- JSON-RPC
- WebSocket
- ASAR packaging
- slash commands

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
