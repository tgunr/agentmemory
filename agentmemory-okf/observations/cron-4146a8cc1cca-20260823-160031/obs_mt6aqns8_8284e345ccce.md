---
type: Error
title: Mail account retrieval failed
description: Attempted to list email accounts via AppleScript
resource: agentmemory://observation/obs_mt6aqns8_8284e345ccce
tags: ["AppleScript", "AppleEvent timeout", "macOS automation", "osascript", "error"]
timestamp: 2026-08-23T21:05:34.947838+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_160031
importance: 3
confidence: 1
---
# Summary

The attempt to retrieve email account names through AppleScript timed out. This indicates that the Mail application is either unresponsive, too large to process within the timeout period, or the AppleEvent bridge is stuck.

## Facts
- Operation 'accounts' via mcp__apple_mcp__mail failed
- Error code: -1712 (AppleEvent timed out)
- Underlying command used osascript to query Mail.app

## Concepts
- AppleScript
- AppleEvent timeout
- macOS automation
- osascript

_Importance: 3 · Confidence: 1_
