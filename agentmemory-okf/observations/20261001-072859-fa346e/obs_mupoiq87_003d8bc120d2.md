---
type: CommandRun
title: Lua and PrusaSlicer environment check
description: Terminal command verifying Lua installation and PrusaSlicer presence on macOS
resource: agentmemory://observation/obs_mupoiq87_003d8bc120d2
tags: ["Lua interpreter", "PrusaSlicer application", "macOS application discovery", "commandrun"]
timestamp: 2026-10-01T15:18:39.171792+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A terminal command checked for Lua installations and PrusaSlicer on the system. Lua 5.5.1 is installed via Homebrew at /opt/homebrew/bin/lua. PrusaSlicer.app is not at the expected path, but PrusaSlicer-3.0.0-alpha11.app exists in /Applications alongside other Prusa applications.

## Facts
- Lua binary located at /opt/homebrew/bin/lua
- Lua version is 5.5.1 from Lua.org, PUC-Rio
- No PrusaSlicer.app at /Applications/PrusaSlicer.app
- PrusaSlicer-3.0.0-alpha11.app exists in /Applications
- Other Prusa apps present: Original Prusa Drivers, Prusa.app, PrusaLink.app

## Concepts
- Lua interpreter
- PrusaSlicer application
- macOS application discovery

## Files
- `/opt/homebrew/bin/lua`
- `/Applications/PrusaSlicer-3.0.0-alpha11.app`

_Importance: 3 · Confidence: 1_
