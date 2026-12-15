---
type: Error
title: Mail account retrieval failed
description: Attempted to list mail accounts via AppleScript
resource: agentmemory://observation/obs_mt69uv9q_fc14bb38b038
tags: ["AppleScript timeout", "AppleEvent error -1712", "macOS automation", "osascript", "error"]
timestamp: 2026-08-23T20:40:51.658945+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_153027
importance: 3
confidence: 1
---
# Summary

The attempt to fetch email account names via AppleScript failed because the Mail application did not respond within the timeout period. This indicates a potential hang in the Mail app or a system-level AppleEvent bottleneck.

## Facts
- Operation 'accounts' failed using mcp__apple_mcp__mail tool
- The underlying AppleScript execution encountered an error: AppleEvent timed out (-1712)
- The command attempted to iterate through Mail accounts using osascript

## Concepts
- AppleScript timeout
- AppleEvent error -1712
- macOS automation
- osascript

_Importance: 3 · Confidence: 1_
