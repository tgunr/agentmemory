---
type: CommandRun
title: Desktop app build failed on missing export in inline-refs
description: npm run build in apps/desktop exited; Vite/Rolldown bundling error before any output bundle
resource: agentmemory://observation/obs_ms6pblkd_970fa22aec03
tags: ["Vite build", "Rolldown", "missing export", "npm workspace", "Electron desktop build", "commandrun"]
timestamp: 2026-07-29T23:14:04.134985+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 6
confidence: 1
---
# Summary

The desktop app build in the hermes-agent repo failed during Vite/Rolldown bundling with a missing export from a chat composer inline-refs module. The failure aborted the build before bundling or native dependency staging, so no desktop bundle was produced. The reported exit_code 0 is misleading due to the output pipe.

## Facts
- Ran `npm run build` in /Users/davec/.hermes/hermes-agent/apps/desktop (workspace hermes@0.17.0) with output piped through `tail -30`.
- Build failed with a Rolldown/Vite "Missing export" error traced to a module path ending in app/chat/composer/inline-refs (full path truncated in log).
- npm reported error code 1 for lifecycle script `build`, whose command chains assert-root-install, write-build-stamp, vite build, bundle-electron-main, and stage-native-deps.
- Process reported exit_code 0 even though npm failed, likely because the pipe to `tail` returns tail's exit status and masks npm's failure.

## Concepts
- Vite build
- Rolldown
- missing export
- npm workspace
- Electron desktop build

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 6 · Confidence: 1_
