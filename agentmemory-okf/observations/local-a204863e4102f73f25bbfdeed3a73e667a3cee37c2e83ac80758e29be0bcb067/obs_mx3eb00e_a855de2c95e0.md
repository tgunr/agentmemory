---
type: Error
title: Terminal command timed out
description: Execution of osascript and hermes kanban list failed
resource: agentmemory://observation/obs_mx3eb00e_a855de2c95e0
tags: ["AppleScript", "osascript", "command timeout", "AppleEvent timeout", "kanban list", "error"]
timestamp: 2026-11-30T15:00:53.582214+00:00
source: agentmemory
session_id: local-a204863e4102f73f25bbfdeed3a73e667a3cee37c2e83ac80758e29be0bcb067
importance: 3
confidence: 1
---
# Summary

The attempt to fetch calendar events via AppleScript and filter a kanban list failed because the combined command exceeded the allocated 14s timeout. The AppleEvent itself timed out before the terminal command could complete.

## Facts
- Command combined osascript for Calendar events and hermes kanban list via awk
- The process hit a 14-second timeout (exit code 124)
- AppleEvent error: Calendar got an error: AppleEvent timed out. (-1712)

## Concepts
- AppleScript
- osascript
- command timeout
- AppleEvent timeout
- kanban list

_Importance: 3 · Confidence: 1_
