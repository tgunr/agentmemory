---
type: FileRead
title: Read Electron main.ts deep link and theme IPC code
description: Read lines 16620+ from desktop/electron/main.ts during Hermes desktop development
resource: agentmemory://observation/obs_mxuahsk9_711237ab0166
tags: ["Electron IPC", "VS Code marketplace themes", "deep link routing", "hermes protocol", "fileread"]
timestamp: 2026-12-19T10:43:58.809097+00:00
source: agentmemory
session_id: local-28c6b1b8986589d37fe7b6ed9f15b37253a6686b4d97fa862c3d33682612933d
importance: 3
confidence: 1
---
# Summary

The read captured Electron main process logic for VS Code marketplace theme retrieval and hermes deep-link routing. It matters because it shows how the desktop app accepts vendor Add to Hermes and plugin install links while preserving a generic URL parsing layer and requiring confirmation for installs.

## Facts
- read_file succeeded for /home/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts with offset 16620 and limit 220; no error.
- The section registers ipcMain handlers hermes:vscode-theme:fetch and hermes:vscode-theme:search that lazily import ./vscode-marketplace and fetch or search marketplace themes.
- Deep link handling defines HERMES_PROTOCOL as hermes-dev in dev and hermes otherwise, with DEEPLINK_SCHEMES including hermes-dev and hermes only in dev.
- Incoming URLs are parsed generically into kind, name, and params; install-shaped links require explicit user confirmation in the renderer.
- Deep links can arrive via macOS open-url, Windows/Linux second-instance argv, or Windows/Linux cold-start argv; pending state is tracked in _pendingDeepLink and _rendererReadyForDeepLink.

## Concepts
- Electron IPC
- VS Code marketplace themes
- deep link routing
- hermes protocol

## Files
- `/home/davec/.hermes/hermes-agent/apps/desktop/electron/main.ts`

_Importance: 3 · Confidence: 1_
