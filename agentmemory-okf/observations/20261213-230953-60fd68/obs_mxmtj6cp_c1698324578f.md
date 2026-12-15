---
type: discovery
title: Review desktop plugin architecture and SDK
description: Reading references/desktop-plugins.md
resource: agentmemory://observation/obs_mxmtj6cp_c1698324578f
tags: ["ESM plugins", "hot-reloading", "plugin-sdk", "Electron IPC", "runtime shims", "discovery"]
timestamp: 2026-12-14T05:14:46.633565+00:00
source: agentmemory
session_id: 20261213_230953_60fd68
importance: 7
confidence: 1
---
# Summary

The agent retrieved documentation for the Hermes desktop plugin system. This defines the plugin shape, allowed dependencies, SDK surface, and how to interact with the host environment via the Electron IPC bridge.

## Facts
- Plugins are stored in ~/.hermes/desktop-plugins/ and are hot-reloaded via fs-watch.
- Plugins must be plain ESM with a default export containing id, name, description, and a register(ctx) function.
- Allowed imports are strictly limited to @hermes/plugin-sdk, react, and react/jsx-runtime.
- The SDK provides host.state.model (readonly atom), Tip (tooltip), and cn (classname joiner).
- Files can be read via window.hermesDesktop.readFileText(path) with a 512 KiB cap.
- Plugin location is determined by desktopPluginsRoot() in apps/desktop/electron/fs-ipc.ts.

## Concepts
- ESM plugins
- hot-reloading
- plugin-sdk
- Electron IPC
- runtime shims

## Files
- `references/desktop-plugins.md`
- `apps/desktop/electron/fs-ipc.ts`

_Importance: 7 · Confidence: 1_
