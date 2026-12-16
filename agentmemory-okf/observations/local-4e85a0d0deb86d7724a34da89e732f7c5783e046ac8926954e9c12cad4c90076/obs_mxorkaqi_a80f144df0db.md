---
type: CommandRun
title: Search for Categorize Panel Voice application
description: Locating app binaries and installation paths via terminal
resource: agentmemory://observation/obs_mxorkaqi_a80f144df0db
tags: ["macOS Spotlight search", "mdfind", "application discovery", "commandrun"]
timestamp: 2026-12-15T13:55:12.090078+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 3
confidence: 1
---
# Summary

The user attempted to locate all instances of the "Categorize Panel Voice" application using mdfind and directory listing. Multiple paths were identified in the user's local Applications folder, including both a directory and a .app bundle.

## Facts
- mdfind found a directory at /Users/davec/Applications/categorize-panel-voice
- mdfind found an app bundle at /Users/davec/Applications/Categorize Panel Voice.app
- The command returned exit code 1, likely due to the 2>/dev/null redirection or empty trash results

## Concepts
- macOS Spotlight search
- mdfind
- application discovery

## Files
- `/Users/davec/Applications/categorize-panel-voice`
- `/Users/davec/Applications/Categorize Panel Voice.app`

_Importance: 3 · Confidence: 1_
