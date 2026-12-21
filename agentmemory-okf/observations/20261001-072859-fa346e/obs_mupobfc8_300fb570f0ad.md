---
type: CommandRun
title: Inspect PrusaSlicer CustomGCode Type enum
description: Fetched the upstream CustomGCode.hpp header and grepped the enum definition.
resource: agentmemory://observation/obs_mupobfc8_300fb570f0ad
tags: ["PrusaSlicer CustomGCode enum", "C++ header inspection", "custom G-code", "commandrun"]
timestamp: 2026-10-01T15:12:58.469407+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A terminal command fetched the PrusaSlicer CustomGCode header from GitHub and inspected its Type enum. The result establishes the enum's line locations but does not show all enum members or surrounding logic.

## Facts
- Command downloaded https://raw.githubusercontent.com/prusa3d/PrusaSlicer/master/src/slic3r-domain/include/Slic3r/Domain/CustomGCode.hpp to /tmp/dcg.hpp.
- grep found enum class Type at line 7.
- The enum includes Template at line 12 and Undef at line 43.

## Concepts
- PrusaSlicer CustomGCode enum
- C++ header inspection
- custom G-code

## Files
- `/tmp/dcg.hpp`

_Importance: 3 · Confidence: 1_
