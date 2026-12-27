---
type: CommandRun
title: Inspected desktop app test scripts and config files
description: Ran grep on package.json and listed vite/vitest configs in the Hermes desktop app directory
resource: agentmemory://observation/obs_muo3cruu_5fcabf84c252
tags: ["vitest", "package.json scripts", "desktop application testing", "vite config", "commandrun"]
timestamp: 2026-09-30T12:38:23.235374+00:00
source: agentmemory
session_id: 20260930_072826_2d5a05
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the desktop app's package.json, revealing npm scripts for desktop build/testing via scripts/test-desktop.mjs and a vitest UI project script. The presence of vite.config.ts and vitest.config.ts confirms the project uses Vite and Vitest for its desktop application test infrastructure.

## Facts
- package.json defines desktop test scripts on lines 54-60: test:desktop, test:desktop:all, test:desktop:dmg, test:desktop:msix, test:desktop:existing, test:desktop:fresh, test:desktop:lifecycle, all using node scripts/test-desktop.mjs
- Line 66 defines "test:ui": "vitest run --project ui"
- Config files exist: vite.config.ts and vitest.config.ts
- Working directory: ~/.hermes/hermes-agent/apps/desktop

## Concepts
- vitest
- package.json scripts
- desktop application testing
- vite config

## Files
- `~/.hermes/hermes-agent/apps/desktop/package.json`
- `~/.hermes/hermes-agent/apps/desktop/vite.config.ts`
- `~/.hermes/hermes-agent/apps/desktop/vitest.config.ts`

_Importance: 4 · Confidence: 1_
