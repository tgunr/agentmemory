---
type: CommandRun
title: Retrieved PopClip app scripting definition and URL scheme
description: SSH command to pro.local read PopClip.sdef and Info.plist
resource: agentmemory://observation/obs_mxueeg36_830c64d0e8c7
tags: ["AppleScript sdef", "macOS URL scheme", "PopClip", "app scripting dictionary", "commandrun"]
timestamp: 2026-12-19T12:33:21.138878+00:00
source: agentmemory
session_id: local-8e65b7d7d5d32fc93a69685b20cbc89acce166bd3b6992a042d2c5774fc0793d
importance: 4
confidence: 1
---
# Summary

A terminal command executed over SSH on pro.local inspected the PopClip application bundle, reading its AppleScript sdef dictionary and Info.plist URL scheme registration. The output confirms PopClip exposes a scripting suite with commands to appear, show settings, and open the icon picker, plus registers the custom "popclip" URL scheme for deep linking.

## Facts
- SSH command ran on pro.local with BatchMode=yes and 20s timeout
- PopClip.sdef defines "PopClip Suite" (code: PopC) with application class inheriting standard application
- PopClip responds to AppleScript commands: appear, show settings, show icon picker
- PopClip application has boolean property "enabled" (code: Pena) to control automatic appearance
- Info.plist CFBundleURLSchemes contains "popclip" URL scheme
- Command completed successfully with exit code 0

## Concepts
- AppleScript sdef
- macOS URL scheme
- PopClip
- app scripting dictionary

## Files
- `/Applications/Setapp/PopClip.app/Contents/Resources/PopClip.sdef`
- `/Applications/Setapp/PopClip.app/Contents/Info.plist`

_Importance: 4 · Confidence: 1_
