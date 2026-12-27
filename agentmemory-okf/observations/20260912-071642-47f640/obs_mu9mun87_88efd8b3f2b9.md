---
type: CommandRun
title: Inspect vitest configs and package scripts in desktop app
description: Ran in ~/.hermes/hermes-agent/apps/desktop to check build tooling and plugin-sdk alias
resource: agentmemory://observation/obs_mu9mun87_88efd8b3f2b9
tags: ["Vite config", "npm scripts", "module aliasing", "Hermes desktop app", "commandrun"]
timestamp: 2026-09-20T09:47:37.107484+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command to inspect the desktop app's build configuration, listing vite/vitest config files, dumping npm scripts from package.json, and grepping for a plugin-sdk alias. It confirmed both vite.config.ts and vitest.config.ts exist, and that @hermes/plugin-sdk is aliased to the local SDK source at src/sdk/index.ts in vite.config.ts:217. This documents the local development tooling setup for the Hermes desktop application.

## Facts
- Working directory: ~/.hermes/hermes-agent/apps/desktop
- Config files present: vite.config.ts and vitest.config.ts
- package.json scripts include dev, dev:renderer, dev:electron, build, pack, dist, clean, and profile variants
- '@hermes/plugin-sdk' is aliased to path.resolve(__dirname, './src/sdk/index.ts') in vite.config.ts line 217
- Command completed with exit code 0

## Concepts
- Vite config
- npm scripts
- module aliasing
- Hermes desktop app

## Files
- `~/.hermes/hermes-agent/apps/desktop/vite.config.ts`
- `~/.hermes/hermes-agent/apps/desktop/vitest.config.ts`
- `~/.hermes/hermes-agent/apps/desktop/package.json`

_Importance: 4 · Confidence: 1_
