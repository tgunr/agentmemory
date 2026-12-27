---
type: CommandRun
title: Desktop app Vite build succeeded with warnings
description: Build of hermes-agent desktop app (v0.17.0) via npm run build, exit code 0
resource: agentmemory://observation/obs_mtd51fd9_e46ae35f1ab9
tags: ["Vite build", "Rolldown", "dynamic import chunking", "Electron main and preload bundles", "native dependency staging", "commandrun"]
timestamp: 2026-08-28T16:00:22.794374+00:00
source: agentmemory
session_id: 20260828_103628_84228a
importance: 5
confidence: 1
---
# Summary

The desktop app build ran successfully and passed its post-build asset assertion, but emitted an ineffective dynamic import warning plus heavy Babel plugin time. These build details are relevant for understanding bundle structure and possible build-time optimization.

## Facts
- Build completed in 11.80s with exit code 0; postbuild assert-dist-built.mjs verified dist/index.html and assets present.
- Warning INEFFECTIVE_DYNAMIC_IMPORT: src/app/session/hooks/use-session-actions/utils.ts is dynamically imported by src/app/session/hooks/use-prompt-actions/utils.ts but statically imported by several session tile and contrib files, so it will not be split into another chunk.
- Plugin timings: @rolldown/plugin-babel took 89% of build time, vite:css 4%.
- Bundles produced: dist/electron-main.mjs (1.1mb) and dist/electron-preload.js (32.0kb).
- Native deps staged into dist/node_modules: node-pty for darwin-arm64 and get-windows for darwin.

## Concepts
- Vite build
- Rolldown
- dynamic import chunking
- Electron main and preload bundles
- native dependency staging

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-prompt-actions/utils.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-main.mjs`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/dist/electron-preload.js`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/scripts/assert-dist-built.mjs`

_Importance: 5 · Confidence: 1_
