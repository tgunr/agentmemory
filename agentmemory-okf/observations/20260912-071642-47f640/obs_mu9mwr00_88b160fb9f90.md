---
type: file_write
title: Kilo-usage render harness written to /tmp/kilo-verify/harness.mjs
description: post_tool_call hook after write_file
resource: agentmemory://observation/obs_mu9mwr00_88b160fb9f90
tags: ["test harness", "module shimming", "React 19 jsx-runtime", "nanostores", "kilo-usage plugin", "file_write"]
timestamp: 2026-09-20T09:49:15.307234+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

A test harness was written to faithfully reproduce the kilo-usage desktop plugin runtime-loader contract in isolation. It installs shimmed global namespaces, rewrites imports to kilo-shim: URLs, loads the real plugin file, and verifies both the historical jsx(Chip) missing-props bug and the fixed rendering path.

## Facts
- Wrote 5199 bytes to /private/tmp/kilo-verify/harness.mjs (resolved path)
- Harness loads the actual plugin from /Users/davec/.hermes/desktop-plugins/kilo-usage/plugin.js
- Rewrites bare specifiers (@hermes/plugin-sdk, react, react/jsx-runtime, react/jsx-dev-runtime) to kilo-shim:* globals mirroring the runtime-loader contract
- Installs global SDK namespaces: __HERMES_PLUGIN_SDK__, __HERMES_REACT__, __HERMES_REACT_JSX__, __HERMES_REACT_JSX_DEV__
- Asserts the prior bug (jsx(Chip) with no props) reproduces as "Cannot read properties of undefined (reading 'key')"
- Asserts fixed source renders without throwing and emits feed text
- Uses nanostores atom for host.state.model and React 19 jsx-runtime singleton

## Concepts
- test harness
- module shimming
- React 19 jsx-runtime
- nanostores
- kilo-usage plugin

## Files
- `/private/tmp/kilo-verify/harness.mjs`

_Importance: 5 · Confidence: 1_
