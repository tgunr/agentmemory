---
type: Observation
title: Loaded hermes-desktop skill v1.3.0 for Electron app build/debug
description: Skill content covering Hermes Desktop renderer, ASAR repacking, and slash commands
resource: agentmemory://observation/obs_mxmakdqa_393fa3903051
tags: ["Electron asar packaging", "React + Vite renderer", "JSON-RPC WebSocket backend", "desktop slash commands", "app.asar.unpacked build pitfall", "observation"]
timestamp: 2026-12-13T20:23:50.146185+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

The agent loaded the hermes-desktop skill to learn how to build, ship, and debug the Electron desktop app. The skill gives a fast ASAR repack workflow plus a key warning that only updating app.asar is insufficient on electron-builder installs because unpacked dist shadows it. This matters for making renderer changes take effect in the running app.

## Facts
- Skill hermes-desktop version 1.3.0, MIT license, author Hermes Agent, platforms macOS and Linux.
- Source lives at hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar with dist/ output; a Python serve/gateway child provides a JSON-RPC backend over WebSocket to the renderer.
- Quick renderer ship without electron-builder: npm run build (tsc -b then vite build to dist/), back up app.asar, extract with npx --yes @electron/asar, swap dist, repack, and atomically replace the original.
- Critical pitfall: on electron-builder installs dist/** is marked unpacked, so packing only app.asar is shadowed by app.asar.unpacked/dist; both must be updated and chunk names compared, not just a marker string.
- Source of truth for desktop slash commands is apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table).
- Surface disambiguation guidance: Hermes Desktop (apps/desktop/...), Hermes WebUI (static/*.js plus static/style.css), or AgentMemory viewer (http://localhost:3113).
- Skill also documents adding rows/actions to a status-bar popup and debugging empty session lists per profile or gateway.

## Concepts
- Electron asar packaging
- React + Vite renderer
- JSON-RPC WebSocket backend
- desktop slash commands
- app.asar.unpacked build pitfall

## Files
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`
- `hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
