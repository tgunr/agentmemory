---
type: CommandRun
title: PrusaSlicer log queried for non-thumbnail entries after 11:17
description: Terminal awk/grep on PrusaSlicer3-dev shared_runtime/log.txt
resource: agentmemory://observation/obs_mupqzm4z_8135ca633f45
tags: ["log analysis", "PrusaSlicer", "Lua plugin metadata", "terminal command", "commandrun"]
timestamp: 2026-10-01T16:27:46.256224+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The terminal command extracted PrusaSlicer runtime log entries after 11:17, filtering out thumbnail renderer noise. The output reveals informational warnings about Lua plugin metadata parsing and the start of a slicing process, useful for diagnosing plugin loading or slicing performance.

## Facts
- Command searched /Users/davec/Library/Application Support/PrusaSlicer3-dev/shared_runtime/log.txt
- Filtered lines from timestamp 11:17 onward, excluding ThumbnailRenderer entries
- Log shows plugin metadata parsing failures for note_badge.lua and com.davec.multiboard macros.lua/geometry.lua with "Missing info table"
- Slicing process started at 11:19:44 for project_id 0, bed_id 71; resident memory 276MB, peak 988MB

## Concepts
- log analysis
- PrusaSlicer
- Lua plugin metadata
- terminal command

## Files
- `/Users/davec/Library/Application Support/PrusaSlicer3-dev/shared_runtime/log.txt`

_Importance: 3 · Confidence: 1_
