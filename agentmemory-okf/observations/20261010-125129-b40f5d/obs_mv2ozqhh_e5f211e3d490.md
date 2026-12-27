---
type: discovery
title: Viewed hermes-ui desktop plugins reference
description: references/desktop-plugins.md
resource: agentmemory://observation/obs_mv2ozqhh_e5f211e3d490
tags: ["desktop plugins", "Hermes plugin SDK", "status bar contributions", "ESM hot-reload", "IPC file reading", "discovery"]
timestamp: 2026-10-10T17:52:52.947031+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

The agent read the hermes-ui skill reference for desktop plugins, capturing how to build ESM plugins that hot-reload into the running app, register status-bar chips, read local files through a restricted IPC bridge, and verify syntax. This defines the contract for any plugin the agent may author or debug.

## Facts
- Desktop plugin root is ~/.hermes/desktop-plugins/ — app-level (not profile-scoped), fs-watched/poll-rescanned, hot-reloads into the running Electron app with no relaunch or asar repack.
- Plugins are plain ESM with a default export exposing id, name, description, defaultEnabled, and register(ctx); allowed imports are only @hermes/plugin-sdk, react, and react/jsx-runtime.
- Status-bar contributions register under statusBar.left or statusBar.right; core compact text is around order 100, so 110+ lands after it; render items become live chips via useStatusbarContributions.
- SDK surface includes host.state.model (readonly atom of the focused session's model slug), Tip tooltip wrapper, cn classname helper, plus host.state.gateway, focusedSessionId, and focusedUsage.
- Renderer file reads go through window.hermesDesktop.readFileText(path) returning { text, binary, truncated } with a 512 KiB cap; no fs module or shelling out is available.
- Syntax verification: copy plugin to /tmp/check.mjs and run node --check (bare .js fails on ESM imports); the scanned root is desktopPluginsRoot() in apps/desktop/electron/fs-ipc.ts.

## Concepts
- desktop plugins
- Hermes plugin SDK
- status bar contributions
- ESM hot-reload
- IPC file reading

## Files
- `references/desktop-plugins.md`

_Importance: 4 · Confidence: 1_
