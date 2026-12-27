---
type: file_edit
title: Add --symmetrical flag to dxf-colorize CLI
description: Argparse option for ramp-mode mirror-axis coloring
resource: agentmemory://observation/obs_mun4ftps_363c3d19434f
tags: ["argparse", "CLI option", "ramp mode gradient", "symmetrical coloring", "file_edit"]
timestamp: 2026-09-29T20:20:59.052779+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

Added a new --symmetrical CLI option to the dxf-colorize argparse configuration. It enables ramp mode to detect a mirror axis and color each side separately, sweeping outward from the axis. The flag sits alongside the existing ramp-rate and gradient-stops options.

## Facts
- File edited: /Users/davec/usr/bin/dxf-colorize
- Added --symmetrical boolean flag (action='store_true')
- Help text: ramp mode: detect a mirror axis; each side is colored separately, sweeping out from the axis
- Inserted after --ramp-rate argument, before --color argument

## Concepts
- argparse
- CLI option
- ramp mode gradient
- symmetrical coloring

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 5 · Confidence: 1_
