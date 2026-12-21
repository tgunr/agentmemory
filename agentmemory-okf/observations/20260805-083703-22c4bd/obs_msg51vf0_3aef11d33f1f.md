---
type: CommandRun
title: Inspect Hermes desktop package.json and backend connection strings
description: Extracted ASAR frontend at /tmp/hermes-asar-extract; identified Hermes 0.17.0 Electron shell and gateway references
resource: agentmemory://observation/obs_msg51vf0_3aef11d33f1f
tags: ["Electron ASAR extraction", "desktop app architecture", "gateway WebSocket connection", "Hermes dashboard", "package.json dependency audit", "commandrun"]
timestamp: 2026-08-05T13:44:19.744532+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 5
confidence: 1
---
# Summary

The desktop frontend bundle was unpacked from an Electron ASAR into /tmp/hermes-asar-extract, and its package.json shows Hermes 0.17.0 by Nous Research built as a native Electron shell (entry dist/electron-main.mjs) with an assistant-ui + React + CodeMirror + xterm stack. Grepping the built dist confirmed the renderer talks to a "gateway" backend over WebSocket (ws://) and references HERMES_DASHBOARD, though the default localhost:8787 port is not hardcoded in dist. This establishes the client architecture needed to understand how the desktop app connects to the Hermes agent backend.

## Facts
- package.json: name "hermes", productName "Hermes", version 0.17.0, description "Native desktop shell for Hermes Agent.", author "Nous Research", type "module", main "dist/electron-main.mjs"
- Requires Node engine >=22.22.0
- Key dependencies: @assistant-ui/core 0.2.23, @assistant-ui/react 0.14.24, @assistant-ui/react-streamdown 0.3.5, @nous-research/ui 0.18.2, @hermes/shared (file:../shared), @tanstack/react-query 5.101.2, @tanstack/react-virtual 3.14.6, CodeMirror 6 packages, @xterm/addon-fit & addon-serialize, @dnd-kit core/sortable/utilities, @nanostores/react, @tabler/icons-react, @icons-pack/react-simple-icons, @tailwindcss/vite 4.3.3, @tailwindcss/typography, @audiowave/react, @chenglou/pretext, @streamdown/code, @vscode/codicons, @lezer/highlight
- Grep of dist/ output: 435 occurrences of "gateway", 221 of "Gateway", 3 of "HERMES_DASHBOARD", 3 of "ws://"; no matches for "localhost:8787"
- Command exit code 0, no errors

## Concepts
- Electron ASAR extraction
- desktop app architecture
- gateway WebSocket connection
- Hermes dashboard
- package.json dependency audit

## Files
- `/tmp/hermes-asar-extract/package.json`
- `/tmp/hermes-asar-extract/dist`

_Importance: 5 · Confidence: 1_
