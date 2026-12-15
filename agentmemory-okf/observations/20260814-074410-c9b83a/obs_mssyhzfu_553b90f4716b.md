---
type: CommandRun
title: Verify OpenSCAD textmetrics flag behavior
description: Testing text measurement accuracy with and without --enable textmetrics
resource: agentmemory://observation/obs_mssyhzfu_553b90f4716b
tags: ["OpenSCAD", "textmetrics", "font metrics", "OpenSCAD CLI flags", "commandrun"]
timestamp: 2026-08-14T13:01:54.468092+00:00
source: agentmemory
session_id: 20260814_074410_c9b83a
importance: 5
confidence: 1
---
# Summary

The user ran a shell script to compare OpenSCAD's estimated text width against its actual metrics when using the textmetrics flag. This confirms that the --enable textmetrics flag is necessary for accurate text size calculations in OpenSCAD scripts.

## Facts
- Without --enable textmetrics, sample_w is estimated at 27 for "2 x 1 x 3".
- With --enable textmetrics, sample_w is measured precisely at 25.596.
- The script calculates text scaling based on the measured width.

## Concepts
- OpenSCAD
- textmetrics
- font metrics
- OpenSCAD CLI flags

## Files
- `/tmp/tm_test.scad`

_Importance: 5 · Confidence: 1_
