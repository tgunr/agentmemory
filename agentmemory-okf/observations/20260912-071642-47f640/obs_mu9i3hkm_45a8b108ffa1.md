---
type: FileRead
title: Read hello-runtime plugin.runtime.js source
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hello-runtime/plugin.runtime.js
resource: agentmemory://observation/obs_mu9i3hkm_45a8b108ffa1
tags: ["runtime plugin", "blob import", "SDK injection", "ESM", "jsx()", "fileread"]
timestamp: 2026-09-20T07:34:31.603449+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Read the runtime plugin example source that ships as raw text and goes through the real runtime pipeline. It is plain ESM JS using jsx() calls, imports from the Hermes plugin SDK and React JSX runtime, and registers a status bar chip component displaying runtime gateway state.

## Facts
- File is raw text (?raw) shipped to runtime pipeline: specifier rewrite → SDK/react shim blobs → blob import → register
- Imports { cn, host, Tip, useValue } from '@hermes/plugin-sdk' and { jsx, jsxs } from 'react/jsx-runtime'
- Defines RuntimeChip component reading gateway state via useValue(host.state.gateway)
- Exports default plugin with id 'hello-runtime', registers component 'chip' at area 'statusBar.right' order 110
- Total lines: 38, file size: 1173 bytes, not truncated

## Concepts
- runtime plugin
- blob import
- SDK injection
- ESM
- jsx()

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/plugins/hello-runtime/plugin.runtime.js`

_Importance: 5 · Confidence: 1_
