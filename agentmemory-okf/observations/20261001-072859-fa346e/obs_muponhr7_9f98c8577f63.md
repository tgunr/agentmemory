---
type: CommandRun
title: Lua 5.5 lacks math.hypot function
description: Terminal command checking Lua version and math library availability
resource: agentmemory://observation/obs_muponhr7_9f98c8577f63
tags: ["Lua 5.5", "math library", "standard library functions", "commandrun"]
timestamp: 2026-10-01T15:22:21.472101+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The terminal command verified Lua 5.5 is installed and checked for math.hypot availability. The result shows math.hypot is nil (undefined) in Lua 5.5 while math.sqrt works normally, indicating the hypot function is missing from the standard math library in this version.

## Facts
- Lua version is 5.5
- math.hypot returns nil (not available in Lua 5.5)
- math.sqrt(2) returns 1.4142135623730951
- Command exited with code 0, no errors

## Concepts
- Lua 5.5
- math library
- standard library functions

_Importance: 3 · Confidence: 1_
