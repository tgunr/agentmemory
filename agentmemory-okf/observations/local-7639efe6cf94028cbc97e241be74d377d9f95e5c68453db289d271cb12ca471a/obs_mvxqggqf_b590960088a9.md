---
type: discovery
title: Skill Discovery: hermes-desktop
description: Overview of Hermes Desktop development and debugging workflows
resource: agentmemory://observation/obs_mvxqggqf_b590960088a9
tags: ["Electron app development", "React + Vite", "JSON-RPC via WebSocket", "ASAR packaging", "Electron hot-patching", "discovery"]
timestamp: 2026-11-01T11:14:44.528347+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 5
confidence: 1
---
# Summary

The user retrieved the 'hermes-desktop' skill, which provides essential documentation for building, debugging, and deploying the Hermes Desktop Electron application. It includes specific workflows for hot-patching the renderer without a full rebuild and details on how the architecture interacts with a Python backend.

## Facts
- Hermes Desktop is an Electron app located at `hermes-agent/apps/desktop`.
- The renderer uses React + Vite, bundled into `app.asar`.
- A Python `serve`/`gateway` child process provides a JSON-RPC backend via WebSocket.
- Slash commands are defined in `apps/desktop/src/lib/desktop-slash-commands.ts`.
- Quick renderer fixes require updating both `app.asar` and `app.asar.unpacked/dist` to avoid shadowing issues.

## Concepts
- Electron app development
- React + Vite
- JSON-RPC via WebSocket
- ASAR packaging
- Electron hot-patching

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
