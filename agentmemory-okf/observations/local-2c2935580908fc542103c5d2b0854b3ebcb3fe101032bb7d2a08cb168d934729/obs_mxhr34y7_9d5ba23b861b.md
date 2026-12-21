---
type: CommandRun
title: Inspect desktop app package.json scripts and test runner
description: Terminal command in ~/.hermes/hermes-agent read apps/desktop/package.json scripts and scripts/run_tests.sh
resource: agentmemory://observation/obs_mxhr34y7_9d5ba23b861b
tags: ["pnpm scripts", "Electron desktop app", "TypeScript project build configs", "Vite dev server", "electron-builder packaging", "Python build payload", "commandrun"]
timestamp: 2026-12-10T16:07:28.207335+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

The command inspected the Electron desktop app's npm/pnpm script definitions and the local test-runner wrapper to understand the project's build, dev, and packaging workflow. The package.json revealed a standardized set of clean/dev/build/dist scripts across renderer, Electron, and platform packaging targets. The output was truncated, so the exact contents of scripts/run_tests.sh remain partially unknown.

## Facts
- Command executed in ~/.hermes/hermes-agent using terminal; status ok, duration 114ms, no error.
- Inspected apps/desktop/package.json scripts and the first 40 lines of scripts/run_tests.sh; output was truncated before the full test-runner contents were shown.
- Scripts use pnpm and include clean targets (clean, clean:e2e, clean:renderer, clean:electron) that run tsc --build with --clean for e2e, renderer, and electron configs.
- Dev setup runs renderer (Vite on 127.0.0.1:5174) and Electron concurrently via pnpm dev, with dev:electron waiting on the renderer and bundling the Electron main process with node scripts/bundle-electron-main.mjs.
- Build/packaging uses node scripts/build.mjs, node scripts/build-webapp.mjs, and node scripts/run-electron-builder.mjs; dist targets include mac (dmg/zip), win (msix), and linux (AppImage/deb/rpm).
- Additional scripts cover i18n:keys, smoke:browser-host, perf (node scripts/perf/run.mjs), and desktop update reproduction cases (update:shim, update:repro:fresh/behind/error/gate).

## Concepts
- pnpm scripts
- Electron desktop app
- TypeScript project build configs
- Vite dev server
- electron-builder packaging
- Python build payload

## Files
- `apps/desktop/package.json`
- `scripts/run_tests.sh`

_Importance: 3 · Confidence: 1_
