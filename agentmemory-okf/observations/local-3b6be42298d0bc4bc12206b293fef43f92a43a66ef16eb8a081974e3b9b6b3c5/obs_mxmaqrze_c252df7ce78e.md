---
type: CommandRun
title: Inspected Hermes macOS app bundle structure
description: Electron app Contents, Frameworks, and passiveCold string search
resource: agentmemory://observation/obs_mxmaqrze_c252df7ce78e
tags: ["Electron app bundle structure", "macOS desktop application", "app.asar", "Electron Framework", "commandrun"]
timestamp: 2026-12-13T20:28:48.554910+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

Explored the Hermes desktop Electron app bundle on macOS to understand its structure and searched for the "passiveCold" string, which was not found. The app uses Electron Framework with a GPU helper process, typical of Electron-based desktop applications.

## Facts
- App path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- Contents include: Frameworks, Info.plist, MacOS, PkgInfo, Resources
- app.asar.unpacked is 38M; Contents/Frameworks is 317M
- Frameworks include Electron Framework.framework and Hermes Helper (GPU).app
- grep for "passiveCold" returned 0 matches in app.asar and unpacked dist assets
- Command completed successfully with exit code 0

## Concepts
- Electron app bundle structure
- macOS desktop application
- app.asar
- Electron Framework

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 4 · Confidence: 1_
