---
type: file_edit
title: Added --symmetrical example to dxf-colorize help text
description: Documentation line for mirrored ramp halves feature
resource: agentmemory://observation/obs_mun4fu9r_c1b406f4cf5a
tags: ["CLI help text", "ramp coloring", "symmetrical mode", "file_edit"]
timestamp: 2026-09-29T20:20:59.772491+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

Updated the CLI help/examples block in dxf-colorize to document the new --symmetrical flag, which produces mirrored ramp halves each swept from the axis. This is a documentation-only change reflecting an underlying feature addition.

## Facts
- File modified: /Users/davec/usr/bin/dxf-colorize
- Added help example: dxf-colorize part.dxf --mode ramp --symmetrical # mirrored halves, each swept from the axis
- Inserted after the existing --ramp-rate 30 example line

## Concepts
- CLI help text
- ramp coloring
- symmetrical mode

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
