---
type: Error
title: Probe DXF sample 111.dxf failed at bbox import
description: Python ezdxf inspection stopped before computing extents
resource: agentmemory://observation/obs_muvdlx55_8233ea1fbe18
tags: ["ezdxf", "DXF", "SPLINE entities", "bounding box", "error"]
timestamp: 2026-10-05T14:59:49.381329+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 2
confidence: 1
---
# Summary

The inspection successfully read the DXF and found 86 SPLINE entities, all color 250, but stopped when it attempted to import bounding_box from ezdxf. The failed import prevented the bbox and layout-related output from being calculated.

## Facts
- Sample /Users/davec/Desktop/DXF/Samples/111.dxf contains 86 entities, all SPLINE.
- All 86 spline entities use color 250.
- Importing bounding_box from ezdxf raised ImportError: cannot import name 'bounding_box'.
- Bounding box extents were not computed because the script failed first.

## Concepts
- ezdxf
- DXF
- SPLINE entities
- bounding box

## Files
- `/Users/davec/Desktop/DXF/Samples/111.dxf`

_Importance: 2 · Confidence: 1_
