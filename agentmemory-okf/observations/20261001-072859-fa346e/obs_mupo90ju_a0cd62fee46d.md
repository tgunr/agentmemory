---
type: CommandRun
title: Attempt to download CustomGCode.cpp
description: Failed HTTP request for PrusaSlicer source file
resource: agentmemory://observation/obs_mupo90ju_a0cd62fee46d
tags: ["C++ source code", "GitHub repository", "HTTP 404 error", "PrusaSlicer", "commandrun"]
timestamp: 2026-10-01T15:11:05.990254+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 2
confidence: 1
---
# Summary

The agent attempted to fetch a specific C++ source file from the PrusaSlicer repository using curl. The request failed with a 404 error, indicating the file path is incorrect or the file has moved.

## Facts
- Command attempted to download CustomGCode.cpp from PrusaSlicer GitHub repository
- HTTP response code was 404 (Not Found)
- Download size was 14 bytes (likely the error message text)

## Concepts
- C++ source code
- GitHub repository
- HTTP 404 error
- PrusaSlicer

## Files
- `custom_gcode.cpp`

_Importance: 2 · Confidence: 1_
