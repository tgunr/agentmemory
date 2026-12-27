---
type: CommandRun
title: AppleScript Music library cloud status query fails with syntax error
description: Terminal osascript command exited with code 1
resource: agentmemory://observation/obs_my425ytg_60b02ddebf84
tags: ["AppleScript", "osascript", "Music library cloud status", "commandrun"]
timestamp: 2026-12-26T06:48:31.876077+00:00
source: agentmemory
session_id: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0
importance: 5
confidence: 1
---
# Summary

A terminal command using osascript to query the Apple Music library track cloud status distribution failed. The AppleScript repeat loop variable "st" caused a syntax error (-2741) when interpolated into a run script expression, preventing the status counts from being retrieved. The command was approved by the user but exited with code 1 after 86 seconds.

## Facts
- Tool: terminal, command ran osascript AppleScript against Music application library playlist 1
- Command attempted to count tracks grouped by cloud status values: matched, uploaded, purchased, subscription, unknown, duplicate, error, removed, no longer available, ineligible, not uploaded, prerelease
- Error: exit 1, AppleScript syntax error at line 87 column 89: "Expected variable name or property but found “st”. (-2741)"
- Duration: 86433 ms, command was user-approved despite osascript security warning
- Task ID: local-d853a69fbb9f0698789034dcf1571e8522fbdb7628b81b63a78622bbd0ec64d0

## Concepts
- AppleScript
- osascript
- Music library cloud status

_Importance: 5 · Confidence: 1_
