---
type: CommandRun
title: Grep for SVG/bezier/tessellation references in NSVGUtils.cpp
description: Searching for nsvg, SVG_PATH, Bezier, edges, tessellate patterns
resource: agentmemory://observation/obs_mupoygyf_5366430474f6
tags: ["nanosvg", "SVG parsing", "bezier flattening", "commandrun"]
timestamp: 2026-10-01T15:30:53.653338+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A grep search across NSVGUtils.cpp located the key entry points for parsing SVG files/strings via nanosvg, plus a bezier-flattening routine inspired by nanosvgrast.h. No matches for SVG_PATH, edges, or tessellate were found in the first 30 results.

## Facts
- File: /tmp/PS/src/slic3r-shared/src/Slic3r/Biz/Emboss/NSVGUtils.cpp
- Line 22: references nsvg__lineTo(NSVGparser*, float, float)
- Line 115: defines nsvgParseFromFile(const std::string& filename, const char* units, float dpi)
- Line 117: calls ::nsvgParseFromFile(filename.c_str(), units, dpi)
- Line 133: defines nsvgParse(const std::string& file_data, const char* units, float dpi)
- Line 140: null-terminates data_copy for nsvg consumption
- Line 141: calls ::nsvgParse(data_copy.get(), units, dpi)
- Line 287: references nsvg__lineTo(NSVGparser*, float, float)
- Line 305: inspired by nanosvgrast.h nsvgRasterize -> nsvg__flattenShape -> nsvg__flattenCubicBez

## Concepts
- nanosvg
- SVG parsing
- bezier flattening

## Files
- `/tmp/PS/src/slic3r-shared/src/Slic3r/Biz/Emboss/NSVGUtils.cpp`

_Importance: 3 · Confidence: 1_
