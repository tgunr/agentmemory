---
type: Error
title: Mail account retrieval timeout
description: Attempted to list mail accounts via AppleScript
resource: agentmemory://observation/obs_mt6bt0la_eebfd86b8e6b
tags: ["AppleScript timeout", "AppleEvent (-1712)", "macOS automation", "osascript", "error"]
timestamp: 2026-08-23T21:35:24.473636+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_163035
importance: 3
confidence: 1
---
# Summary

An attempt to list configured mail accounts via AppleScript timed out. This indicates the Mail application is likely unresponsive or the number of accounts is causing the execution to exceed the AppleEvent timeout limit.

## Facts
- The operation 'accounts' failed using the mcp__apple_mcp__mail tool.
- The error was an AppleEvent timeout (-1712) during an osascript execution.
- The AppleScript attempted to iterate through all accounts in the Mail application to collect their names.

## Concepts
- AppleScript timeout
- AppleEvent (-1712)
- macOS automation
- osascript

_Importance: 3 · Confidence: 1_
