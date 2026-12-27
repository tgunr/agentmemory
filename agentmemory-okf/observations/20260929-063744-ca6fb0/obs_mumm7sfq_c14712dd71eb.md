---
type: CommandRun
title: ezdxf script fails due to wrong attribute name 'appid'
description: Python terminal command probing DXF SPLINE true_color and xdata handling
resource: agentmemory://observation/obs_mumm7sfq_c14712dd71eb
tags: ["ezdxf", "DXF file manipulation", "Python attribute error", "commandrun"]
timestamp: 2026-09-29T11:50:51.058761+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

A Python probe script attempted to inspect and modify a DXF file using ezdxf. It successfully set true_color on a SPLINE but crashed when accessing the nonexistent 'appid' attribute on the Drawing object; the correct attribute is 'appids'. The save/reload verification did not run due to the early exit.

## Facts
- Command used ezdxf to read /Volumes/davec/3cl/design/monsterypodkladki.dxf and locate a SPLINE entity in modelspace
- true_color was set to 0x00E6D2 on the SPLINE entity before the failure
- No ACAD xdata existed on the entity (xdata after set: <no ACAD xdata>)
- Failure occurred at print("appid table:", [a.dxf.name for a in d.appid])
- AttributeError: 'Drawing' object has no attribute 'appid'. Did you mean: 'appids'?
- Script exited with code 1 before saving/reloading the output DXF

## Concepts
- ezdxf
- DXF file manipulation
- Python attribute error

## Files
- `/Volumes/davec/3cl/design/monsterypodkladki.dxf`
- `/tmp/dxf-colorize-test/probe3.dxf`

_Importance: 4 · Confidence: 1_
