---
type: discovery
title: Hermes desktop plugin architecture documented
description: references/desktop-plugins.md viewed via skill_view for hermes-ui
resource: agentmemory://observation/obs_mv2qbqhc_4907b8e869d4
tags: ["desktop plugins", "Hermes plugin SDK", "status bar contributions", "hot-reload", "ESM plugin system", "discovery"]
timestamp: 2026-10-10T18:30:12.426954+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 5
confidence: 1
---
# Summary

Viewed the hermes-ui skill reference for desktop plugins. The document describes an ESM-based hot-reloadable plugin system where files in ~/.hermes/desktop-plugins are fs-watched and loaded into the running Electron app without restart. Plugins register status-bar chips via ctx.register using only the @hermes/plugin-sdk shim, react, and react/jsx-runtime, with local file access mediated through window.hermesDesktop.readFileText.

## Facts
- Desktop plugins resolve to ~/.hermes/desktop-plugins (app-level, not profile-scoped); the root is fs-watched so new folders load, saved files hot-reload (prior incarnation disposed first), and removed folders unload into the running app — no relaunch or asar repack.
- Plugins are plain ESM with a default export exposing id, name, description, defaultEnabled, and register(ctx); allowed imports are only @hermes/plugin-sdk, react, and react/jsx-runtime, rewritten to live shims by the loader.
- Contributions use ctx.register(ctx.registerMany) with auto-tracked disposers; status-bar areas are statusBar.left and statusBar.right, order sorts within the area (core compact text ~100, use 110+ to land after it).
- SDK surface includes host.state.model (readonly atom of $currentModel), Tip tooltip wrapper, and cn classname joiner; local file reads use window.hermesDesktop.readFileText(path) with a 512 KiB cap — no fs module or shell access.
- Verification: node --check on a copied .mjs file; scan root confirmed in apps/desktop/electron/fs-ipc.ts via desktopPluginsRoot() = path.join(hermesHome, 'desktop-plugins').

## Concepts
- desktop plugins
- Hermes plugin SDK
- status bar contributions
- hot-reload
- ESM plugin system

## Files
- `references/desktop-plugins.md`

_Importance: 5 · Confidence: 1_
