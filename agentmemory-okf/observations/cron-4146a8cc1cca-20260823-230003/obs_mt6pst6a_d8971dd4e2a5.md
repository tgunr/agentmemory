---
type: Error
title: Mail operation failed: AppleEvent timeout
description: Attempt to list mail accounts via AppleScript
resource: agentmemory://observation/obs_mt6pst6a_d8971dd4e2a5
tags: ["AppleScript", "AppleEvent timeout", "macOS automation", "osascript", "error"]
timestamp: 2026-08-24T04:07:09.486836+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260823_230003
importance: 3
confidence: 1
---
# Summary

An attempt to retrieve a list of email accounts through the Mail application timed out. This suggests the Mail app might be unresponsive or the AppleScript execution exceeded the allocated time limit.

## Facts
- Operation 'accounts' failed using mcp__apple_mcp__mail
- Error code: -1712 (AppleEvent timed out)
- The underlying command used AppleScript (osascript) to query the Mail application

## Concepts
- AppleScript
- AppleEvent timeout
- macOS automation
- osascript

_Importance: 3 · Confidence: 1_
