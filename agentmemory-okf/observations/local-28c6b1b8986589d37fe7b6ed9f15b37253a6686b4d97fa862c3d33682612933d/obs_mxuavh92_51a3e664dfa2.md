---
type: discovery
title: Hermes deep-link protocol and handler files identified
description: Terminal grep for hermes:// links and launch deep-link handler in desktop app
resource: agentmemory://observation/obs_mxuavh92_51a3e664dfa2
tags: ["deep linking", "hermes:// URI scheme", "Electron desktop app protocol handler", "discovery"]
timestamp: 2026-12-19T10:54:37.334838+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 5
confidence: 1
---
# Summary

An investigation command located the hermes:// URI scheme documentation and the Electron-side deep-link handling files. This matters because it establishes how external links launch or focus the Hermes Desktop app and how skill installation links are routed through the same deep-link pipeline.

## Facts
- Command searched apps/docs/content/en/user-guide/desktop.md for "open-url" or "hermes://" and listed electron files containing "handleLaunchDeepLink"
- Documentation states hermes://launch opens Hermes Desktop or brings a running window to front and ignores anything after "launch"
- Skill install links use hermes://skill/install?identifier=... pattern opened via Hermes Marketplace "Install in Hermes" buttons
- Deep link handler files found: apps/desktop/electron/deep-link-protocol.ts, deep-link-protocol.test.ts, and main.ts
- Command completed successfully with exit code 0 and no errors

## Concepts
- deep linking
- hermes:// URI scheme
- Electron desktop app protocol handler

## Files
- `apps/docs/content/en/user-guide/desktop.md`
- `apps/desktop/electron/deep-link-protocol.ts`
- `apps/desktop/electron/deep-link-protocol.test.ts`
- `apps/desktop/electron/main.ts`

_Importance: 5 · Confidence: 1_
