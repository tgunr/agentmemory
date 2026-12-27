---
type: CommandRun
title: Inspected Hermes desktop build stamp and JS asset count
description: Remote SSH check on pro.local of Hermes app build and tooling
resource: agentmemory://observation/obs_mvula7m8_9a10d1987db9
tags: ["Hermes desktop app", "asar unpacked assets", "build stamp", "remote SSH diagnostics", "Node.js and npm availability", "zsh command not found", "commandrun"]
timestamp: 2026-10-30T06:26:36.167995+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

A remote SSH diagnostic checked the Hermes desktop build stamp, asar-unpacked JS assets, Node/npm availability, desktop node_modules, and profiles. The build was stamped on 2026-09-20 with sourceMode false, 984 JS asset entries were found, and desktop node_modules exists, but node and npm are unavailable in the remote zsh PATH. This helps diagnose runtime or build-tooling gaps for the Hermes desktop environment.

## Facts
- ~/.hermes/desktop-build-stamp.json contains contentHash 9e77a9e57772db7734e9e8d20337882951be5694f996f5b632a8f8a4875ea52a, sourceMode false, and builtAt 2026-09-20T10:20:09.521363+00:00.
- ~/.hermes contains directories and files including assets, attachments, audio_cache, backups, bin, bootstrap-cache, bot_relay, and cache.
- ls /Applications/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets | grep -c js returned 984.
- node -v and npm -v failed in the remote zsh shell with command not found for node and npm.
- /Users/davec/.hermes/hermes-agent/apps/desktop/node_modules exists.
- The ~/.hermes/profiles listing returned no entries.
- The overall terminal command exit code was 0 despite the node and npm not-found errors.

## Concepts
- Hermes desktop app
- asar unpacked assets
- build stamp
- remote SSH diagnostics
- Node.js and npm availability
- zsh command not found

## Files
- `~/.hermes/desktop-build-stamp.json`
- `/Applications/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/node_modules`
- `~/.hermes/profiles`

_Importance: 4 · Confidence: 1_
