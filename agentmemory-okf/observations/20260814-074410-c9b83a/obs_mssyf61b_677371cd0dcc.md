---
type: discovery
title: OpenSCAD textmetrics availability probe
description: Tested whether textmetrics is enabled by default or requires --enable textmetrics
resource: agentmemory://observation/obs_mssyf61b_677371cd0dcc
tags: ["OpenSCAD", "textmetrics", "feature flag", "CAD text measurement", "discovery"]
timestamp: 2026-08-14T12:59:43.049481+00:00
source: agentmemory
session_id: 20260814_074410_c9b83a
importance: 6
confidence: 1
---
# Summary

A test script was run to determine OpenSCAD's textmetrics feature availability. The probe showed textmetrics is disabled by default and becomes available only when --enable textmetrics is passed. This is useful for conditional code that needs text measurement support.

## Facts
- Created /tmp/detect.scad calling textmetrics(text="ABC", size=5, font="Aldo") and echoing whether the result is undefined.
- Running OpenSCAD without the flag produced ECHO: "UNDEF (disabled)" and undef.
- Running OpenSCAD with --enable textmetrics produced ECHO: "DEFINED (enabled)" and a metrics object.
- Returned metrics included position=[0.0128, -0.0704]; size=[14.003, 4.9216]; ascent=4.8512; descent=-0.0704; offset=[0, 0]; advance=[14.2788, 0].
- Both terminal commands exited with code 0.

## Concepts
- OpenSCAD
- textmetrics
- feature flag
- CAD text measurement

## Files
- `/tmp/detect.scad`
- `/tmp/detect.stl`
- `/tmp/detect2.stl`

_Importance: 6 · Confidence: 1_
