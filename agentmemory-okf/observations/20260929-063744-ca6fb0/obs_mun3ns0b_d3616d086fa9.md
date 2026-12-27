---
type: file_edit
title: Added viridis mode usage example to dxf-colorize
description: Inserted new example line before ramp-rate example
resource: agentmemory://observation/obs_mun3ns0b_d3616d086fa9
tags: ["CLI usage examples", "dxf-colorize", "viridis colormode", "file_edit"]
timestamp: 2026-09-29T19:59:10.471991+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

A patch added a new CLI usage example for the --mode viridis option to the dxf-colorize script's documentation section, placing it among other mode examples like palette, ramp, solid, and outline.

## Facts
- Added line: dxf-colorize part.dxf --mode viridis               # classic viridis look
- Inserted before dxf-colorize part.dxf --mode ramp --ramp-rate 30
- Patch succeeded; lint skipped (no linter for files)
- Surrounding examples include --mode palette, --palette, --mode ramp --ramp-colors, --mode solid, --mode outline

## Concepts
- CLI usage examples
- dxf-colorize
- viridis colormode

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
