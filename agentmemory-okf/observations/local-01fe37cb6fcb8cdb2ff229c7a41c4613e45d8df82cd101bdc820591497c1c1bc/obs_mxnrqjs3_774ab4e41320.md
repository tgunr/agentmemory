---
type: Error
title: Python script failed with AttributeError in ezdxf
description: Attempting to convert DXF spline to path
resource: agentmemory://observation/obs_mxnrqjs3_774ab4e41320
tags: ["ezdxf", "DXF parsing", "Python AttributeError", "NoneType error", "error"]
timestamp: 2026-12-14T21:12:17.571729+00:00
source: agentmemory
session_id: local-01fe37cb6fcb8cdb2ff229c7a41c4613e45d8df82cd101bdc820591497c1c1bc
importance: 5
confidence: 1
---
# Summary

A terminal command running a Python script failed because the `ezdxf` query for a 'SPLINE' entity returned None, causing a subsequent method call to fail on a NoneType object. This indicates the target DXF file does not contain a spline or the query criteria are incorrect for this file.

## Facts
- The script failed at `p=ezpath.make_path(s)`
- `doc.modelspace().query('SPLINE').first` returned `None`
- The `AttributeError: 'NoneType' object has no attribute 'dxftype'` confirms the query found no spline entities
- Target file: /Users/davec/Library/CloudStorage/GoogleDrive-davec@carltontc.com/My Drive/Design/SVGPrintables/Real Estate SVG Bundle/Realtor Design SVG Bundle/This girl sells real estate.dxf

## Concepts
- ezdxf
- DXF parsing
- Python AttributeError
- NoneType error

## Files
- `/Users/davec/Library/CloudStorage/GoogleDrive-davec@carltontc.com/My Drive/Design/SVGPrintables/Real Estate SVG Bundle/Realtor Design SVG Bundle/This girl sells real estate.dxf`

_Importance: 5 · Confidence: 1_
