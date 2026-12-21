---
type: CommandRun
title: Inspect PopClip.app Info.plist and resources via SSH
description: Remote SSH command on pro.local examining Setapp PopClip.app bundle
resource: agentmemory://observation/obs_mxuee9yg_8e50a84358a7
tags: ["macOS app bundle", "Info.plist", "URL scheme", "AppleScript automation", "PopClip extension", "SSH remote inspection", "commandrun"]
timestamp: 2026-12-19T12:33:13.192052+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 5
confidence: 1
---
# Summary

A terminal command was executed over SSH to pro.local to inspect the Setapp installation of PopClip.app. The output exposed the app's Info.plist URL types, AppleScript automation permissions, scripting definition file, and the contents of its Resources and MacOS directories, revealing its automation and extension capabilities.

## Facts
- Command ran via SSH with BatchMode=yes and 20s timeout on host pro.local
- PopClip CFBundleShortVersionString is 2026.11, CFBundleVersion is 6285, LSMinimumSystemVersion is 13.5
- Registered URL scheme: com.pilotmoon.popclip-urlscheme; URL types include com.netscape.javascript-source and org.typescriptlang.typescript-source
- NSAppleScriptEnabled is true; OSAScriptingDefinition is PopClip.sdef; Apple events usage description present
- Resources directory contains applescript folder and PopClip.sdef; MacOS directory contains Helper and PopClip executables

## Concepts
- macOS app bundle
- Info.plist
- URL scheme
- AppleScript automation
- PopClip extension
- SSH remote inspection

## Files
- `/Applications/Setapp/PopClip.app/Contents/Info.plist`

_Importance: 5 · Confidence: 1_
