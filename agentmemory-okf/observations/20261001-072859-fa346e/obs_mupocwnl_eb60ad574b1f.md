---
type: CommandRun
title: Searched CustomGCode::Type::Template usages and print_z assignment
description: grep over PS codebase for template custom gcode references
resource: agentmemory://observation/obs_mupocwnl_eb60ad574b1f
tags: ["CustomGCode::Type::Template", "TickCodeManager", "custom gcode template", "slicer preview ticks", "commandrun"]
timestamp: 2026-10-01T15:14:07.566201+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Ran grep to locate all usages of CustomGCode::Type::Template across the PS slicer codebase and to find where print_z is assigned in Print.cpp. Template custom gcode is consumed by preview/tick rendering code and stored as template_custom_gcode in viewer data. The print_z assignment search found nothing, indicating that variable may be named differently or set elsewhere.

## Facts
- CustomGCode::Type::Template used in GCode.cpp:2177 checking gcode_type
- FdmViewerWrapper.cpp:804 maps Template case to m_data.template_custom_gcode
- DoubleSliderForLayers.cpp references Template at lines 816, 817, 1504, 1506, 2117, 2175 for tick rendering
- TickCodeManager.cpp:87-89 constructs TickCode with CustomGCode::Type::Template from gcode()
- grep for print_z = in src/libslic3r/src/libslic3r/Print.cpp returned no matches

## Concepts
- CustomGCode::Type::Template
- TickCodeManager
- custom gcode template
- slicer preview ticks

## Files
- `src/libslic3r/src/libslic3r/GCode.cpp`
- `src/slic3r-shared/src/Slic3r/App/Preview/FdmViewerWrapper.cpp`
- `src/slic3r-shared/src/Slic3r/App/Preview/DoubleSliderForLayers.cpp`
- `src/slic3r-shared/src/Slic3r/App/Preview/TickCodeManager.cpp`
- `src/libslic3r/src/libslic3r/Print.cpp`

_Importance: 4 · Confidence: 1_
