---
type: CommandRun
title: Investigate Categorize Panel Voice persistence and registration
description: Searching LaunchServices, running processes, and login items
resource: agentmemory://observation/obs_mxorlkls_f162b687899d
tags: ["LaunchServices", "macOS persistence", "LaunchAgents", "lsregister", "login items", "commandrun"]
timestamp: 2026-12-15T13:56:11.536700+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 4
confidence: 1
---
# Summary

The user ran a diagnostic command to find out how 'Categorize Panel Voice' is registered and if it's running. Results show the app is registered in LaunchServices but is not currently running, has no corresponding LaunchAgent, and is not set as a login item.

## Facts
- Application 'Categorize Panel Voice' is registered with bundle ID com.davec.categorize-panel-voice
- App path: /Users/davec/Applications/Categorize Panel Voice.app
- Executable: Contents/MacOS/CategorizePanel
- Requires microphone and speech recognition permissions
- No active LaunchAgents found in ~/Library/LaunchAgents matching 'categ'
- No 'CategorizePanel' process was found running via pgrep
- The app is not present in the user's macOS login items

## Concepts
- LaunchServices
- macOS persistence
- LaunchAgents
- lsregister
- login items

## Files
- `/Users/davec/Applications/Categorize Panel Voice.app`

_Importance: 4 · Confidence: 1_
