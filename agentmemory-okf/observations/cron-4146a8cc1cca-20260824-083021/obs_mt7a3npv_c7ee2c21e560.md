---
type: Error
title: Mail account retrieval timeout
description: mcp__apple_mcp__mail operation failed
resource: agentmemory://observation/obs_mt7a3npv_c7ee2c21e560
tags: ["AppleScript", "AppleEvent timeout", "macOS automation", "osascript", "error"]
timestamp: 2026-08-24T13:35:27.950866+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260824_083021
importance: 3
confidence: 1
---
# Summary

Attempted to list mail accounts via AppleScript, but the Mail application failed to respond within the allotted time. This indicates a timeout issue when communicating with the macOS Mail app via AppleEvents.

## Facts
- Operation: accounts
- Error: AppleEvent timed out (-1712)
- Underlying command: AppleScript (osascript) targeting Mail application

## Concepts
- AppleScript
- AppleEvent timeout
- macOS automation
- osascript

_Importance: 3 · Confidence: 1_
