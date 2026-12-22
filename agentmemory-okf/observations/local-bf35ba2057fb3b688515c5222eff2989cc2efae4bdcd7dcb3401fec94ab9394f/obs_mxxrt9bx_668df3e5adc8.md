---
type: CommandRun
title: osascript System Events error: Application isn't running
description: Terminal command attempted to query System Settings windows via AppleScript
resource: agentmemory://observation/obs_mxxrt9bx_668df3e5adc8
tags: ["AppleScript", "osascript", "macOS System Events", "macOS automation", "commandrun"]
timestamp: 2026-12-21T21:12:05.757771+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 3
confidence: 1
---
# Summary

A terminal command ran osascript with an AppleScript snippet that asked System Events to enumerate windows of the System Settings application. The target application was not running, so AppleScript produced error -600 ("Application isn't running"), although the shell command itself exited with code 0 and the hook reported the call as successful.

## Facts
- Command used osascript to send AppleScript to System Events targeting the System Settings app
- AppleScript returned error -600: "Application isn't running" because System Settings was not active
- Shell exit code was 0 despite the AppleScript execution error
- Duration was 1106 ms; hook recorded is_error: false and status: ok

## Concepts
- AppleScript
- osascript
- macOS System Events
- macOS automation

_Importance: 3 · Confidence: 1_
