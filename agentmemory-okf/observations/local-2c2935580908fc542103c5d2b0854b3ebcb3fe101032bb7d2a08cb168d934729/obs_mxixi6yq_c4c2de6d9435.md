---
type: CommandRun
title: pnpm run i18n:keys failed with 190 esbuild resolve errors
description: pixelarticons/react module resolution broken in i18n key extraction script
resource: agentmemory://observation/obs_mxixi6yq_c4c2de6d9435
tags: ["esbuild module resolution", "pixelarticons", "i18n key extraction", "commandrun"]
timestamp: 2026-12-11T11:54:54.530976+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

The i18n key extraction script (scripts/i18n-keys.mjs) invokes esbuild, which fails to resolve any pixelarticons/react/*.js icon modules, producing 190 resolution errors. The root cause is likely a mismatch between the pixelarticons package's export paths and the import paths used in src/lib/pixel-icon-registry.ts.

## Facts
- Command run in /Users/davec/.hermes/hermes-agent/apps/desktop: pnpm run i18n:keys
- Script executed: node scripts/i18n-keys.mjs
- esbuild build failed with 190 errors
- Errors report "Could not resolve" for pixelarticons/react/*.js files (e.g., AArrowUp.js, Algorithm.js, AppWindows.js, Archive.js, ArrowBarDown.js)
- Node.js v22.22.3, esbuild 0.28.2
- pnpm lifecycle command exited with code 1

## Concepts
- esbuild module resolution
- pixelarticons
- i18n key extraction

## Files
- `apps/desktop/scripts/i18n-keys.mjs`
- `apps/desktop/src/lib/pixel-icon-registry.ts`

_Importance: 6 · Confidence: 1_
