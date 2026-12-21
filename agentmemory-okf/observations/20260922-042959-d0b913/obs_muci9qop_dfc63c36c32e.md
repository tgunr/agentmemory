---
type: discovery
title: Loaded hermes-desktop skill for Electron app build and debugging
description: Skill documentation for Hermes Desktop (apps/desktop), covering renderer rebuild and asar repack ship path
resource: agentmemory://observation/obs_muci9qop_dfc63c36c32e
tags: ["Electron app packaging", "asar repack", "React + Vite renderer build", "WebSocket JSON-RPC gateway", "macOS code signing with node-pty", "desktop slash commands", "Hermes Desktop vs WebUI vs AgentMemory viewer", "discovery"]
timestamp: 2026-09-22T10:02:41.878686+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 5
confidence: 1
---
# Summary

The agent loaded the hermes-desktop skill to get guidance for building and repacking the Hermes Desktop Electron app. The skill documents a fast asar-replacement ship path that avoids a slow electron-builder run, plus caveats about asar tooling, size differences, macOS code-signing failures, and which app surface a UI bug belongs to.

## Facts
- Skill source is hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar under dist/, with a Python serve/gateway child providing a JSON-RPC backend over WebSocket.
- Quick ship path without electron-builder: run npm run build (tsc -b & vite build) to produce dist/, back up the installed app.asar, extract with npx --yes @electron/asar, replace dist/, pack with @electron/asar, then atomic swap to app.asar with a .prev backup.
- asar is often not installed globally; use npx --yes @electron/asar rather than a bare asar command.
- Old electron-builder-compressed app.asar is about 9 MB; a plain asar pack is about 46 MB, and that size jump is normal, not corruption; verify with npx @electron/asar list "$ASAR" | grep dist/assets/index-.
- The asar repack overwrites the installed app bundle and requires explicit user approval before the destructive swap.
- On mini.local, npm run dist:mac fails at the final code-signing stage because macOS cannot re-sign node-pty's prebuilt pty.node; the app.asar is already written to release/ before that failure.
- Source of truth for desktop slash commands is apps/desktop/src/lib/desktop-slash-commands.ts (the DESKTOP_COMMAND_SPECS table).
- When a UI anomaly is reported without naming the app, confirm the surface: Hermes Desktop sidebar/renderer (apps/desktop/...), Hermes WebUI (static/*.js + static/style.css), or AgentMemory viewer (http://localhost:3113).

## Concepts
- Electron app packaging
- asar repack
- React + Vite renderer build
- WebSocket JSON-RPC gateway
- macOS code signing with node-pty
- desktop slash commands
- Hermes Desktop vs WebUI vs AgentMemory viewer

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
