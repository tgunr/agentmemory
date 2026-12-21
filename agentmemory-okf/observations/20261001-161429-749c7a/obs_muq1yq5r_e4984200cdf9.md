---
type: CommandRun
title: Explored derived tags and vector conversion modules
description: Searched imgtagplus fork for classify/derived usage, git history, and converter/profiler structure
resource: agentmemory://observation/obs_muq1yq5r_e4984200cdf9
tags: ["derived tags", "vector rasterization", "SVG/DXF conversion", "imgtagplus", "commandrun"]
timestamp: 2026-10-01T21:35:00.588024+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 5
confidence: 1
---
# Summary

Ran grep for classify/derived references across imgtagplus Python files, reviewed recent git history, and listed function/class definitions in converter.py and profiler.py. Results show derived_tags is tracked in metadata.py alongside user tags, and the codebase recently added vector (SVG/DXF) rasterization-based tagging capability with dedicated error types and conversion functions.

## Facts
- metadata.py defines derived_tags field at line 174 and accepts it as a parameter at line 227, merging it at line 254
- monitor.py references derived properties at line 25
- Git HEAD commit 2fb81c2: feat(vector): tag SVG/DXF drawings via on-the-fly rasterization
- converter.py defines VectorFormatError, UnsupportedVectorError, ConversionError classes and functions: is_valid_vector, detect_vector_format, rasterize_vector, _rasterize_svg, _rasterize_dxf, RasterHandle
- profiler.py defines get_system_specs, get_model_recommendations, get_profiler_summary
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- derived tags
- vector rasterization
- SVG/DXF conversion
- imgtagplus

## Files
- `imgtagplus/metadata.py`
- `imgtagplus/monitor.py`
- `imgtagplus/converter.py`
- `imgtagplus/profiler.py`

_Importance: 5 · Confidence: 1_
