---
type: CommandRun
title: Inspect Hermes desktop app assets and version
description: Terminal command listing app.asar assets, checking running process, reading CFBundleShortVersionString
resource: agentmemory://observation/obs_mxlyp33p_7c13b84dd2fa
tags: ["Electron app.asar unpacked assets", "CFBundleShortVersionString", "PlistBuddy", "pgrep process check", "commandrun"]
timestamp: 2026-12-13T14:51:34.261473+00:00
source: agentmemory
session_id: 20261213_084704_10fa10
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the Hermes desktop application on macOS. It listed the unpacked Electron app assets, checked for a running Hermes process via pgrep (none found), and read the app version from Info.plist using PlistBuddy, returning 0.0.0.

## Facts
- Command listed JS asset files in ~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets
- pgrep for running Hermes process returned no results (no process found)
- CFBundleShortVersionString from Info.plist is 0.0.0
- Command completed successfully with exit code 0 and duration 76ms

## Concepts
- Electron app.asar unpacked assets
- CFBundleShortVersionString
- PlistBuddy
- pgrep process check

## Files
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Info.plist`
- `~/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar.unpacked/dist/assets`

_Importance: 4 · Confidence: 1_
