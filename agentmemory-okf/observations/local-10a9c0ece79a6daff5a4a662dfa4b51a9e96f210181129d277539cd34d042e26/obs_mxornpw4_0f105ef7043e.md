---
type: CommandRun
title: List build artifacts
description: Checking existence of .app and .dmg bundles
resource: agentmemory://observation/obs_mxornpw4_0f105ef7043e
tags: ["macOS build artifacts", "app bundle", "DMG image", "commandrun"]
timestamp: 2026-12-15T13:57:51.700061+00:00
source: agentmemory
session_id: local-10a9c0ece79a6daff5a4a662dfa4b51a9e96f210181129d277539cd34d042e26
importance: 2
confidence: 1
---
# Summary

The user ran an ls command to verify the output of the build process. Both the macOS application bundle and the DMG disk image were successfully located in the debug directory.

## Facts
- WarpOss.dmg exists at ~/Work/OpenWarp/target/debug/bundle/dmg/WarpOss.dmg (size: 157,718,856 bytes)
- WarpOss.app directory exists at ~/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app
- Both artifacts were last modified on Dec 15 07:57

## Concepts
- macOS build artifacts
- app bundle
- DMG image

## Files
- `/Users/davec/Work/OpenWarp/target/debug/bundle/dmg/WarpOss.dmg`
- `/Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app`

_Importance: 2 · Confidence: 1_
