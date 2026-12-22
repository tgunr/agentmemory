---
type: CommandRun
title: Analyzed DXF spline entities with ezdxf
description: Inspected 110 SPLINE entities; hit DXFAttributeError on start_point
resource: agentmemory://observation/obs_muivyaa6_ed308f79b037
tags: ["ezdxf", "DXF SPLINE entity", "DXFAttributeError", "commandrun"]
timestamp: 2026-09-26T21:12:19.084059+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

A Python script used ezdxf to inspect a DXF file containing 110 spline entities. It found all splines share color 250 and layer 'Layer 1', with 107 closed and 3 open. The script then errored when trying to read 'start_point' because SPLINE entities do not expose that DXF attribute directly.

## Facts
- Read DXF file at /Users/davec/.hermes/images/upload_20260926_161114_1.png using ezdxf
- Modelspace contains 110 SPLINE entities
- All splines are color 250 and on layer 'Layer 1'
- 107 splines are closed, 3 are open
- Accessing 'start_point' on SPLINE raised DXFAttributeError: invalid attribute for SPLINE

## Concepts
- ezdxf
- DXF SPLINE entity
- DXFAttributeError

## Files
- `/Users/davec/.hermes/images/upload_20260926_161114_1.png`

_Importance: 5 · Confidence: 1_
