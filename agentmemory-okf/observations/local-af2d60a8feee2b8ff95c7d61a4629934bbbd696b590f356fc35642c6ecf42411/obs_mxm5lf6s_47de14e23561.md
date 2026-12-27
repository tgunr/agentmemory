---
type: CommandRun
title: Hermes macOS app bundle and process check
description: Diagnostic terminal command inspected the Hermes app version, install symlink, and running process.
resource: agentmemory://observation/obs_mxm5lf6s_47de14e23561
tags: ["macOS app bundle inspection", "plutil", "pgrep process detection", "Hermes desktop app", "symlink installation", "commandrun"]
timestamp: 2026-12-13T18:04:40.612794+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

A diagnostic command checked the Hermes macOS app bundle, its install location, and whether a Hermes process was running. The app is version 0.0.0 and is reached through a symlink from /Applications to the desktop release build. The command failed with exit 1, most likely because pgrep did not find a running Hermes process.

## Facts
- The command used plutil -p on /Applications/Hermes.app/Contents/Info.plist, grep for shortversion or bundleversion, ls -la on /Applications/Hermes.app, and pgrep -fl for a MacOS/Hermes process.
- The app Info.plist reports CFBundleShortVersionString = 0.0.0 and CFBundleVersion = 0.0.0.
- /Applications/Hermes.app is a symlink to /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app.
- The terminal tool returned is_error=true with error_message exit 1; the pgrep check likely found no matching running Hermes process.

## Concepts
- macOS app bundle inspection
- plutil
- pgrep process detection
- Hermes desktop app
- symlink installation

## Files
- `/Applications/Hermes.app/Contents/Info.plist`
- `/Applications/Hermes.app`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 3 · Confidence: 1_
