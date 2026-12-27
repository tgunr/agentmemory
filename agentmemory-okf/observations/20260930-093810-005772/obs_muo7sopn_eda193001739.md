---
type: CommandRun
title: Inspected Hermes desktop package.json scripts
description: Ran terminal command in ~/.hermes/hermes-agent/apps/desktop to list npm scripts and verify vitest binary
resource: agentmemory://observation/obs_muo7sopn_eda193001739
tags: ["npm scripts", "Electron desktop app", "Vitest", "TypeScript project references", "package.json", "commandrun"]
timestamp: 2026-09-30T14:42:44.120006+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 3
confidence: 1
---
# Summary

An agent inspected the npm scripts defined in the Hermes desktop Electron app's package.json and confirmed vitest is installed. This reveals the project's build, dev, test, typecheck, and distribution tooling, which is essential context for working with the desktop application codebase.

## Facts
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- Command extracted scripts from package.json and checked for node_modules/.bin/vitest
- vitest binary exists (OK echoed)
- Key scripts include: dev (concurrently renderer+electron), dev:renderer (vite on port 5174), dev:electron (tsc build + bundle-electron-main + electron), build (node scripts/build.mjs), test:desktop (node scripts/test-desktop.mjs), typecheck (multiple tsconfig projects), lint (eslint src/ electron/), dist:mac/win/linux variants, payload, update repro scripts
- Test scripts support modes: all, dmg, msix, existing, fresh, lifecycle
- Typecheck covers root tsconfig, tsconfig.electron.json, tsconfig.e2e.json, and electron-builder.config.cjs

## Concepts
- npm scripts
- Electron desktop app
- Vitest
- TypeScript project references
- package.json

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`

_Importance: 3 · Confidence: 1_
