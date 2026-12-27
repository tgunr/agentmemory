---
type: CommandRun
title: Inspected Kilo desktop app processes and metadata
description: Ran ps/grep and defaults to check running Kilo processes, app bundle contents, version, and bundle identifier
resource: agentmemory://observation/obs_mvatsyyi_654d6f671828
tags: ["macOS app bundle inspection", "Electron application processes", "Kilo desktop app", "defaults Info.plist reading", "commandrun"]
timestamp: 2026-10-16T10:29:44.824896+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 4
confidence: 1
---
# Summary

Executed a terminal command to inspect the Kilo desktop application on macOS. The command confirmed Kilo is running via multiple processes, identified the app version as 0.1.12, bundle ID as ai.kilo.desktop, and listed the standard macOS .app bundle structure. This establishes baseline facts about the Kilo app installation for context.

## Facts
- Kilo app is installed at /Applications/Kilo.app with version 0.1.12 and bundle identifier ai.kilo.desktop
- Running processes include runtimed-nightly (darwin-arm64), Electron chrome_crashpad_handler, and ~/.hermes/scripts/KiloUsageBar
- App bundle contains CodeResources, Frameworks, Info.plist, MacOS, Resources, PkgInfo, and _CodeSignature directories

## Concepts
- macOS app bundle inspection
- Electron application processes
- Kilo desktop app
- defaults Info.plist reading

## Files
- `/Applications/Kilo.app/Contents/Info.plist`

_Importance: 4 · Confidence: 1_
