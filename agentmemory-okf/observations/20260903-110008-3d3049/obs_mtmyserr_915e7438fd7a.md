---
type: CommandRun
title: osascript AppleScript syntax error targeting BetterTouchTool
description: Terminal command to enumerate BetterTouchTool menu bar items via System Events failed
resource: agentmemory://observation/obs_mtmyserr_915e7438fd7a
tags: ["AppleScript", "osascript", "BetterTouchTool", "macOS System Events automation", "menu bar introspection", "commandrun"]
timestamp: 2026-09-04T13:03:06.180956+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

A terminal command ran an osascript AppleScript intended to introspect BetterTouchTool's menu bar through System Events. The script failed at compile time because "it" is a reserved word in AppleScript and cannot be used as a repeat variable, producing syntax error -2741. No menu bar data was retrieved.

## Facts
- Command used osascript with AppleScript to tell System Events process "BetterTouchTool" to list menu bar items
- AppleScript error: 180:182: syntax error: Expected variable name or property but found "it". (-2741)
- The loop variable name "it" is a reserved keyword in AppleScript, causing the syntax error
- Exit code reported as 0 despite the syntax error; error field was null
- Script attempted to capture title and description of each menu bar item and return as a list

## Concepts
- AppleScript
- osascript
- BetterTouchTool
- macOS System Events automation
- menu bar introspection

_Importance: 3 · Confidence: 1_
