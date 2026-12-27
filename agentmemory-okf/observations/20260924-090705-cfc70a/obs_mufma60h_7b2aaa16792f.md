---
type: CommandRun
title: List JS/TS source files under apps/
description: Find command in ~/.hermes/hermes-agent, maxdepth 4
resource: agentmemory://observation/obs_mufma60h_7b2aaa16792f
tags: ["file listing", "bootstrap-installer", "desktop dist artifacts", "commandrun"]
timestamp: 2026-09-24T14:18:18.733787+00:00
source: agentmemory
session_id: 20260924_090705_cfc70a
importance: 2
confidence: 1
---
# Summary

Ran a find command to enumerate JS/TS files under the apps directory. It surfaced the bootstrap-installer app source tree and a very large set of prebuilt desktop/dist bundles; output was truncated.

## Facts
- Command: find apps -maxdepth 4 -type f (ts,tsx,js,jsx)
- bootstrap-installer source files found: vite.config.ts, src/app.tsx, src/main.tsx, components (brand-mark, hackery-button, loader, button), lib (utils, format), theme.ts, routes (progress, success, welcome, failure), store.ts, vite-env.d.ts
- desktop/dist contains a large number of built asset bundles (truncated in output)
- Output was truncated due to volume of desktop/dist artifacts

## Concepts
- file listing
- bootstrap-installer
- desktop dist artifacts

## Files
- `apps/bootstrap-installer/vite.config.ts`
- `apps/bootstrap-installer/src/app.tsx`
- `apps/bootstrap-installer/src/main.tsx`
- `apps/bootstrap-installer/src/store.ts`

_Importance: 2 · Confidence: 1_
