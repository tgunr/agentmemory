---
type: file_write
title: Created DXFFile.swift minimal ASCII DXF reader
description: Swift QuickLook shared module; tessellates DXF entities into flat polylines
resource: agentmemory://observation/obs_mw6yoqot_f519c15531d0
tags: ["DXF parsing", "CoreGraphics polyline tessellation", "QuickLook extension", "Swift file I/O", "file_write"]
timestamp: 2026-11-07T22:15:03.193951+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 6
confidence: 1
---
# Summary

A new shared Swift module implementing a minimal ASCII DXF reader was created for the QuickLook extension. It converts the ENTITIES section into flat polylines by tessellating splines, arcs, circles, ellipses, and polyline bulges, exposing load(url:) and parse(data:) and supporting common geometry entities while ignoring text/blocks/hatches/dimensions.

## Facts
- File written to /Users/davec/Desktop/DXF/QuickLook/Shared/DXFFile.swift (12502 bytes)
- Parses ENTITIES section into [DXFShape], where each shape has points, closed flag, and optional DXFColor
- Supports SPLINE (degree-n rational, closed/periodic), LWPOLYLINE with bulge, POLYLINE/VERTEX with bulge, LINE, CIRCLE, ARC, ELLIPSE, POINT
- Ignores TEXT/MTEXT, INSERT (block references), HATCH, and DIMENSION entities
- DXFColor.fromACI maps ACI codes including greys 250-255 and coarse RGB cube 10-249; fromTrueColor decodes 24-bit color
- Public API: DXFFile.load(url:) and DXFFile.parse(data:) returning [DXFShape]
- Curves are tessellated to line segments so the renderer only handles polyline geometry

## Concepts
- DXF parsing
- CoreGraphics polyline tessellation
- QuickLook extension
- Swift file I/O

## Files
- `/Users/davec/Desktop/DXF/QuickLook/Shared/DXFFile.swift`

_Importance: 6 · Confidence: 1_
