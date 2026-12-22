---
type: discovery
title: Retrieved hermes-desktop skill documentation
description: skill_view returned reference docs for building, shipping, and debugging the Hermes Desktop Electron app
resource: agentmemory://observation/obs_mxm9t90x_621b84ffa5df
tags: ["Electron app", "React + Vite renderer", "JSON-RPC over WebSocket", "asar repacking", "desktop slash commands", "discovery"]
timestamp: 2026-12-13T20:02:44.337256+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

The agent invoked skill_view for hermes-desktop and received comprehensive documentation covering app architecture, debugging scenarios, renderer fix workflow, and asar repacking pitfalls. This establishes the Hermes Desktop codebase layout and the correct procedure for shipping UI fixes without a full electron-builder run.

## Facts
- Skill name: hermes-desktop, version 1.2.0, author Hermes Agent, license MIT, platforms macos/linux
- Source lives in hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- Python serve/gateway child process provides JSON-RPC backend the renderer calls over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick renderer fix flow: npm run build, extract app.asar via @electron/asar, replace dist/, repack, atomic swap
- Pitfall: electron-builder --dir builds read from app.asar.unpacked/dist, so repacking app.asar alone is shadowed; must update both and compare chunk names

## Concepts
- Electron app
- React + Vite renderer
- JSON-RPC over WebSocket
- asar repacking
- desktop slash commands

## Files
- `hermes-agent/apps/desktop`
- `hermes-agent/apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 4 · Confidence: 1_
