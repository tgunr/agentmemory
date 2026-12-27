---
type: CommandRun
title: AppleScript window attribute introspection fails on warp-oss process
description: Process unix id 86074, window "Greeting", error -1700 type coercion
resource: agentmemory://observation/obs_mucv5ai0_8c3bcf839f99
tags: ["AppleScript", "System Events", "macOS accessibility", "process introspection", "warp-oss", "osascript", "error -1700", "commandrun"]
timestamp: 2026-09-22T16:03:09.283263+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

An AppleScript was run via osascript to enumerate all attributes of window 1 belonging to the process with unix id 86074. The script failed with a type coercion error (-1700) when trying to convert attribute names to strings. The target application is identified as "warp-oss" with a window titled "Greeting", and no attribute data was successfully retrieved.

## Facts
- Command used osascript with AppleScript targeting application "System Events"
- Target process identified by unix id 86074, resolved to application "warp-oss"
- Window 1 title is "Greeting" with class «class pcap»
- AppleScript execution error -1700: Can't make item 1 of name of every «class attr» into type string
- Script attempted to enumerate all attribute names and values of the window, truncating values over 120 characters
- No attribute data was successfully retrieved before the error
- Tool exit code was 0 with null error, but osascript output contained the AppleScript error

## Concepts
- AppleScript
- System Events
- macOS accessibility
- process introspection
- warp-oss
- osascript
- error -1700

_Importance: 3 · Confidence: 1_
