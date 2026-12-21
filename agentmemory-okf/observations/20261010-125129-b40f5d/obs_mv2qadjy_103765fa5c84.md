---
type: CommandRun
title: Hermes app unpacked dist is stale vs source
description: Compared app.asar.unpacked/dist with apps/desktop/dist
resource: agentmemory://observation/obs_mv2qadjy_103765fa5c84
tags: ["Electron app.asar unpacked resources", "build asset staleness", "desktop app packaging", "commandrun"]
timestamp: 2026-10-10T18:29:09.019373+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

A terminal inspection compared the Electron app's unpacked resources directory against the source dist folder. The packaged app contains a dist copy from 12:13 while the source was rebuilt at 13:23, and they are different inodes, confirming the packaged app is running stale frontend assets relative to the latest build.

## Facts
- app.asar.unpacked/dist exists at ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist
- The two dist directories have different inodes (875866884 vs 875956026), so they are separate copies, not hardlinked
- app.asar.unpacked/dist/index.html mtime: Oct 10 12:13, size 14326 bytes
- apps/desktop/dist/index.html mtime: Oct 10 13:23, size 14326 bytes
- Source dist was rebuilt about one hour after the unpacked app copy was created

## Concepts
- Electron app.asar unpacked resources
- build asset staleness
- desktop app packaging

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist`
- `~/.hermes/hermes-agent/apps/desktop/dist`

_Importance: 4 · Confidence: 1_
