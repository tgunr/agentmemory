---
type: subagent
title: Viewed hermes-desktop skill documentation
description: skill_view tool returned full skill content for Hermes Desktop Electron app
resource: agentmemory://observation/obs_mu9iodu2_ff18fa6ce4b0
tags: ["Electron asar repack", "React Vite renderer", "JSON-RPC WebSocket gateway", "desktop slash commands", "asar extract/pack atomic swap", "subagent"]
timestamp: 2026-09-20T07:50:46.535928+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

The agent invoked skill_view for "hermes-desktop" to load context on the Hermes Desktop Electron app. The skill documents the renderer build/repack workflow, the WebSocket gateway architecture, and the slash command spec location, providing essential reference for desktop UI debugging and shipping renderer fixes without a full electron-builder run.

## Facts
- Skill name: hermes-desktop; covers building, repacking, debugging, and shipping fixes to apps/desktop
- Renderer is React + Vite, bundled into app.asar → dist/; backend is a Python serve/gateway child via JSON-RPC over WebSocket
- Quick ship path: npm run build, extract app.asar with npx --yes @electron/asar, replace dist/, pack back, atomic swap (mv app.asar.new over app.asar)
- Always back up app.asar before the destructive swap; requires explicit user consent
- Plain asar pack produces ~46 MB uncompressed vs electron-builder's ~9 MB compressed — normal, not corruption
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Debug targets include sidebar duplicates, zoom persistence, stale project tree, active-session indicator

## Concepts
- Electron asar repack
- React Vite renderer
- JSON-RPC WebSocket gateway
- desktop slash commands
- asar extract/pack atomic swap

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
