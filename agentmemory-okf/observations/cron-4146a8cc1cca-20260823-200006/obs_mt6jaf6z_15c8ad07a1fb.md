---
type: Error
title: Mail account retrieval timeout
description: Failed to list email accounts via AppleScript
resource: agentmemory://observation/obs_mt6jaf6z_15c8ad07a1fb
tags: ["AppleScript", "AppleEvent timeout", "macOS automation", "osascript", "error"]
timestamp: 2026-08-24T01:04:53.863765+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_200006
importance: 3
confidence: 1
---
# Summary

An attempt to retrieve mail account names via AppleScript timed out. This indicates the Mail application is unresponsive to the AppleEvent or the system is under heavy load, preventing the retrieval of account metadata.

## Facts
- Operation 'accounts' failed using mcp__apple_mcp__mail
- AppleScript execution error: AppleEvent timed out (-1712)
- The command `tell application "Mail" to get name of accounts` caused the timeout

## Concepts
- AppleScript
- AppleEvent timeout
- macOS automation
- osascript

_Importance: 3 · Confidence: 1_
