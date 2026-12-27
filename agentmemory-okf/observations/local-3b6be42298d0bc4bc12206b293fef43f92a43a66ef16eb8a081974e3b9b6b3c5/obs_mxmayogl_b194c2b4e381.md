---
type: file_write
title: Wrote restore-local-build.sh script
description: scripts/restore-local-build.sh — rebuilds local Hermes desktop after hermes update overwrites it
resource: agentmemory://observation/obs_mxmayogl_b194c2b4e381
tags: ["electron desktop app rebuild", "macOS codesign ad-hoc identity", "hermes CLI local development workflow", "app.asar bundle verification", "file_write"]
timestamp: 2026-12-13T20:34:57.237915+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A shell script was created to restore the local desktop build after `hermes update` replaces it with the upstream prebuilt. It performs a fast `npm run pack`, applies macOS signing fixup to preserve TCC grants, validates bundle freshness and content markers, then selectively kills and relaunches the main Hermes process.

## Facts
- File written: scripts/restore-local-build.sh
- Script locates checkout via `hermes --version` install directory, then builds apps/desktop with `npm run pack`
- On macOS, applies `_desktop_macos_relaunchable_fixup` ad-hoc re-sign via hermes_cli.main_desktop and verifies with codesign
- Verifies app.asar mtime is newer than build start and that all --expect markers exist in unpacked dist chunks
- Kills exact MacOS/Hermes main PID (skipping ssh/Helper processes) and relaunches unless --no-relaunch; default marker is projects-all
- Tool call status: ok, duration 237ms, task_id local-3b6be42298d0bc4bc12206b293fef43f

## Concepts
- electron desktop app rebuild
- macOS codesign ad-hoc identity
- hermes CLI local development workflow
- app.asar bundle verification

## Files
- `scripts/restore-local-build.sh`

_Importance: 5 · Confidence: 1_
