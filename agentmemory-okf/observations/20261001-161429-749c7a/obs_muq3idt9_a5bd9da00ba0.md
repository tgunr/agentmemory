---
type: CommandRun
title: Inspected VALUE_LIST_BY_AXIS taxonomy in imgtagplus/tags.py
description: Read canonical axis/value mappings and related constants from the imgtagplus tags module.
resource: agentmemory://observation/obs_muq3idt9_a5bd9da00ba0
tags: ["VALUE_LIST_BY_AXIS", "axis validation", "canonical value taxonomy", "derived process tagging", "Python module constants", "commandrun"]
timestamp: 2026-10-01T22:18:17.322565+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

A grep/sed inspection of imgtagplus/tags.py revealed the canonical axis-to-value taxonomy used by tag validation and derived process tagging. The module defines separate lists for process, geometry kind, material family, machine context, and output intent, along with provenance and confidence constants. This supports consistent tag validation and derived process tagging.

## Facts
- Command ran from /Users/davec/Desktop/DXF/imgtagplus-fork and inspected imgtagplus/tags.py.
- Line 214 defines AXES: tuple[str, ...] = _AXES.
- Line 220 defines VALUE_LIST_BY_AXIS: dict[str, tuple[str, ...]], mapping canonical axis keys to tuples of allowed values.
- The "process" axis values are PROFILE_CUT, POCKET_MILL, ENGRAVE, ETCH, DRILL, MARK, INLAY, FIXTURE, and STENCIL.
- The "geometry_kind" axis values are OPEN_CONTOUR, CLOSED_CONTOUR, FILLED_AREA, HATCH, POLYLINE_CHAIN, POINT_CLOUD, TEXT_BLOCK, and MIXED.
- The "material_family" axis values are WOOD, PLYWOOD, MDF, ACRYLIC, PLASTIC, ALUMINUM, STEEL, BRASS, COPPER, LEATHER, FABRIC, PAPER, CARDBOARD, GLASS, STONE, RUBBER, FOAM, COMPOSITE, and UNKNOWN.
- The "machine_context" axis values are LASER_CO2, LASER_FIBER, DIODE_LASER, CNC_ROUTER, CNC_MILL, PLOTTER, VINYL_CUTTER, PRINTER_UV, 3D_PRINTER, HAND_TOOL, and UNSPECIFIED.
- The "output_intent" axis values are CUT_PATH, ENGRAVE_RASTER, MARKING, TEMPLATE, ARTWORK, PROTOTYPE, PRODUCTION, DOCUMENTATION, and UNKNOWN.
- USER_CONFIRMED_BY is defined as ("user", "taxonomy_owner", "unvetted") for provenance values a user tag may carry.
- DERIVED_CONFIDENCE_THRESHOLD is 0.25; confidence below this is not emitted as a derived process tag.
- VALUE_LIST_BY_AXIS is consumed around line 285 for allowed-value lookup, line 598 via validate_axis_key(axis), and line 610 when iterating keys for an axis.

## Concepts
- VALUE_LIST_BY_AXIS
- axis validation
- canonical value taxonomy
- derived process tagging
- Python module constants

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
