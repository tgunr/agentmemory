---
type: CommandRun
title: AppleScript AXSize read failed on warp-oss Settings window
description: osascript targeting unix id 86074 (warp-oss) window "Settings"
resource: agentmemory://observation/obs_mucvhvlt_eb3262ade5e6
tags: ["AppleScript Accessibility API", "macOS window automation via osascript", "AXSize attribute", "commandrun"]
timestamp: 2026-09-22T16:12:56.507994+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

An AppleScript run via osascript attempted to read and set the AXSize accessibility attribute on the "Settings" window of warp-oss (unix id 86074). The script failed when reading the second element of AXSize with an "Invalid index" error, indicating the attribute did not return an expected two-element size list. Although the AppleScript errored, osascript itself exited with code 0.

## Facts
- Target process unix id 86074, identified as application "warp-oss"
- Target window title is "Settings"
- Error: Can't get item 2 of value of attribute "AXSize" - Invalid index (-1719)
- AppleScript execution error occurred at osascript lines 205:211
- Script attempted to set AXSize to {1400, 900} but failed during the initial read
- osascript exit code was 0 despite the AppleScript execution error

## Concepts
- AppleScript Accessibility API
- macOS window automation via osascript
- AXSize attribute

_Importance: 3 · Confidence: 1_
