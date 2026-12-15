---
type: CommandRun
title: Search for LaunchControl components and plist files
description: Investigating application structure and background services
resource: agentmemory://observation/obs_mxoi96d6_d4faa05f60a7
tags: ["LaunchDaemons", "LaunchAgents", "XPC Services", "LoginItems", "macOS application bundle structure", "commandrun"]
timestamp: 2026-12-15T09:34:36.666557+00:00
source: agentmemory
session_id: local-5fcce7e842c085b362ccc740446afedc5fa20442b2f2a3fb0c1b60c8f35e5868
importance: 4
confidence: 1
---
# Summary

The user executed a complex shell command to map the file structure of LaunchControl, identify its launch daemons, and locate XPC service plists. This is part of an investigation into how the application manages background processes and system services.

## Facts
- Application located at /Applications/LaunchControl.app
- Found LaunchControlHelper-Launchd.plist in /Applications/LaunchControl.app/Contents/Library/LaunchDaemons/
- Identified helper components in /Applications/LaunchControl.app/Contents/Library/LaunchServices/com.soma-zone.LaunchControl.Helper
- Identified LoginItems: JobWatch.app and QuickLaunch.app

## Concepts
- LaunchDaemons
- LaunchAgents
- XPC Services
- LoginItems
- macOS application bundle structure

## Files
- `/Applications/LaunchControl.app`
- `/Applications/LaunchControl.app/Contents/Info.plist`
- `/Applications/LaunchControl.app/Contents/Library/LaunchDaemons/LaunchControlHelper-Launchd.plist`
- `/Applications/LaunchControl.app/Contents/Library/LaunchServices/com.soma-zone.LaunchControl.Helper`

_Importance: 4 · Confidence: 1_
