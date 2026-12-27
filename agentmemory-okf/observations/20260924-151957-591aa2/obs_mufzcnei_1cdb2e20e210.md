---
type: CommandRun
title: List contents of /Applications/OpenWarp.app
description: Verified OpenWarp macOS app bundle exists
resource: agentmemory://observation/obs_mufzcnei_1cdb2e20e210
tags: ["macOS app bundle", "terminal command", "commandrun"]
timestamp: 2026-09-24T20:24:09.591025+00:00
source: agentmemory
session_id: 20260924_151957_591aa2
importance: 1
confidence: 1
---
# Summary

Ran ls -la on /Applications/OpenWarp.app to inspect the installed application bundle. The directory follows the standard macOS .app structure with a Contents folder, confirming OpenWarp is installed.

## Facts
- Path /Applications/OpenWarp.app exists as a directory owned by davec:admin
- Contains a single Contents subdirectory (standard macOS app bundle layout)
- Command exited with code 0

## Concepts
- macOS app bundle
- terminal command

## Files
- `/Applications/OpenWarp.app`

_Importance: 1 · Confidence: 1_
