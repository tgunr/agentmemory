---
type: file_edit
title: Patched hermes-desktop skill with desktop plugins documentation
description: skill_manage patch operation added plugin architecture guide
resource: agentmemory://observation/obs_mu9n9oay_813aea76746b
tags: ["Desktop plugins", "React 19 JSX runtime", "SDK allow-list / shim specifiers", "Error boundary logging", "jsdom verification", "hermes-desktop skill", "file_edit"]
timestamp: 2026-09-20T09:59:18.344650+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

The hermes-desktop skill was patched via skill_manage to add detailed documentation about desktop plugins, covering their hot-loaded architecture, registration API, two key pitfalls (React 19 JSX props requirement and SDK import allow-list), and verification strategies using local harnesses without needing the renderer or DevTools.

## Facts
- Skill "hermes-desktop" received a patch adding desktop plugins documentation before the "## Verification" section
- Plugins are hot-loaded renderer contributions in ~/.hermes/desktop-plugins/<name>/plugin.js, watched by runtime-loader.ts with no rebuild or restart needed
- Contributions live in ~/.hermes/plugins/contributions.json; crashes are logged to ~/.hermes/logs/desktop.log as [error-boundary:contrib:<id>:<component>] <message> with stack ending at render (blob:…:<line>:<col>)
- Pitfall: React 19 production jsx runtime throws "Cannot read properties of undefined (reading 'key')" for jsx(C) and jsx(C, undefined); always write jsx(Component, {})
- Pitfall: plugins can only import SDK allow-list (@hermes/plugin-sdk, react, react/jsx-runtime); bare specifiers are rewritten to shim:/g: URLs from globalThis SDK object built in sdk/runtime.ts
- Reference plugin shape is src/plugins/hello-runtime/plugin.runtime.js using jsx(Chip, {}) and useValue from SDK (nanostores useStore)
- Verification without renderer uses module.register() loader hook resolving shim: specifiers to temp plugin.js with rewritten imports; harnesses at /tmp/kilo-verify/harness.mjs (no-throw) and /tmp/kilo-verify/mount2.mjs (paints)
- jsdom mounts require hard-exit timer; act() caused hang, plain createRoot().render() + setTimeout flush completes

## Concepts
- Desktop plugins
- React 19 JSX runtime
- SDK allow-list / shim specifiers
- Error boundary logging
- jsdom verification
- hermes-desktop skill

## Files
- `~/.hermes/desktop-plugins/<name>/plugin.js`
- `~/.hermes/plugins/contributions.json`
- `~/.hermes/logs/desktop.log`
- `sdk/runtime.ts`
- `src/plugins/hello-runtime/plugin.runtime.js`
- `/tmp/kilo-verify/harness.mjs`
- `/tmp/kilo-verify/mount2.mjs`

_Importance: 5 · Confidence: 1_
