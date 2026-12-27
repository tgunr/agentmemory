---
type: discovery
title: TUI launch mechanism in hermes-agent
description: How the TypeScript/Ink TUI is structured and started
resource: agentmemory://observation/obs_mu9i7mqd_1d632afb859e
tags: ["Ink TUI", "npm workspaces", "tsx entry point", "discovery"]
timestamp: 2026-09-20T07:37:44.915873+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The TUI is a separate TypeScript/Ink workspace under ui-tui. It launches via tsx src/entry.tsx in dev or a prebuilt dist/entry.js. The hermes-ink subpackage must be built first. No bin field was found in the inspected slice, so launch likely goes through the Python CLI or npm script.

## Facts
- Root package.json lists "ui-tui" and "ui-tui/packages/*" as workspaces
- ui-tui/dist contains entry.js as the built entry point
- ui-tui/package.json scripts: dev (build:ink + tsx watch), start (tsx src/entry.tsx), build (node scripts/build.mjs), visual, typecheck, lint
- hermes-ink package built via build:ink before dev

## Concepts
- Ink TUI
- npm workspaces
- tsx entry point

## Files
- `package.json`
- `ui-tui/package.json`
- `ui-tui/dist/entry.js`

_Importance: 4 · Confidence: 1_
