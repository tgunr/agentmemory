---
type: file_edit
title: Add --symmetrical flag to dxf-colorize help text
description: CLI help now documents ramp mode that colors mirror-symmetric sides identically
resource: agentmemory://observation/obs_mun4fu3w_f136a5f04e9e
tags: ["CLI help text", "mirror symmetry", "color ramp", "file_edit"]
timestamp: 2026-09-29T20:20:59.561022+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

The patch added a --symmetrical option to the dxf-colorize CLI help. It describes a ramp mode that detects the drawing's mirror-symmetry axis and applies the color ramp independently to each side, so mirrored shapes receive identical colors.

## Facts
- File edited: /Users/davec/usr/bin/dxf-colorize
- New flag --symmetrical added to help text between --ramp-related option and --color
- Mode detects the drawing's mirror-symmetry axis and colors each side separately, sweeping the full ramp outward from the axis so mirrored shapes get identical colors

## Concepts
- CLI help text
- mirror symmetry
- color ramp

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 4 · Confidence: 1_
