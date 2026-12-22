---
type: subagent
title: View hermes-desktop skill content
description: skill_view tool invocation for hermes-desktop
resource: agentmemory://observation/obs_mu9o6ndi_a951b53ee264
tags: ["Hermes Desktop", "Electron app", "asar repack", "React + Vite", "JSON-RPC WebSocket", "desktop slash commands", "gateway-probe", "subagent"]
timestamp: 2026-09-20T10:24:56.787635+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 5
confidence: 1
---
# Summary

The agent invoked skill_view to retrieve the hermes-desktop skill, which documents how to build, repack, debug, and ship fixes to the Hermes Desktop Electron app. The skill covers the React+Vite renderer bundled in app.asar, the Python JSON-RPC WebSocket gateway, slash command specs, and the asar repack ship path including backup requirements and compressed vs uncompressed size differences.

## Facts
- Skill name: hermes-desktop
- Description: Build, repack, debug, and ship fixes to the Hermes Desktop Electron app (apps/desktop)
- Source: hermes-agent/apps/desktop; renderer is React + Vite bundled into app.asar → dist/
- Backend: Python serve/gateway child providing JSON-RPC backend the renderer calls over WebSocket
- Slash command source of truth: apps/desktop/src/lib/desktop-slash-commands.ts (DESKTOP_COMMAND_SPECS table)
- Quick renderer fix path: npm run build, then extract/repack app.asar using npx --yes @electron/asar
- asar repack requires user approval before destructive swap of installed app bundle
- Plain asar pack is uncompressed (~46 MB) vs electron-builder-compressed (~9 MB); size jump is normal
- Covers WebSocket gateway-probe technique for introspecting live gateway data
- Debugging symptoms include duplicate sidebar entries, wrong counts, stale project tree, zoom not persisting

## Concepts
- Hermes Desktop
- Electron app
- asar repack
- React + Vite
- JSON-RPC WebSocket
- desktop slash commands
- gateway-probe

## Files
- `hermes-agent/apps/desktop`
- `apps/desktop/src/lib/desktop-slash-commands.ts`

_Importance: 5 · Confidence: 1_
