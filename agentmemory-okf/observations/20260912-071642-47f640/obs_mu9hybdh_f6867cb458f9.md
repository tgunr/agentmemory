---
type: discovery
title: Hermes Desktop Electron app skill loaded
description: Build, repack, debug, and ship fixes to apps/desktop renderer
resource: agentmemory://observation/obs_mu9hybdh_f6867cb458f9
tags: ["Electron app.asar repack", "React Vite renderer", "WebSocket JSON-RPC gateway", "desktop slash commands", "discovery"]
timestamp: 2026-09-20T07:30:30.291259+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 6
confidence: 1
---
# Summary

The hermes-desktop skill was loaded, covering the Electron app's architecture (React+Vite renderer in app.asar, Python gateway over WebSocket), the fast asar repack ship path, and debugging guidance. It emphasizes confirming which UI surface a bug belongs to before fixing, and requires user approval before overwriting the installed app bundle.

## Facts
- Source lives at hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- Python serve/gateway child provides JSON-RPC backend over WebSocket
- Quick ship path: npm run build, then extract/pack app.asar via npx --yes @electron/asar (global asar often missing)
- Old asar is electron-builder-compressed (~9 MB); plain asar pack is uncompressed (~46 MB) — size jump is normal
- Asar repack overwrites installed app bundle and requires explicit user approval before destructive swap
- On mini.local dev build, npm run dist:mac fails at code-signing (node-pty prebuilt pty.node cannot be re-signed)
- Confirm UI surface first: Hermes Desktop sidebar/renderer vs Hermes WebUI (static/*.js) vs AgentMemory viewer (localhost:3113)
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS)

## Concepts
- Electron app.asar repack
- React Vite renderer
- WebSocket JSON-RPC gateway
- desktop slash commands

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 6 · Confidence: 1_
