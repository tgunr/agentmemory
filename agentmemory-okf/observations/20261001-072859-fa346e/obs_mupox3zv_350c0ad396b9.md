---
type: CommandRun
title: Inspected Slic3r Lua Project API in ProjectApi.cpp
description: grep from /tmp/PS for Lua Project API declarations
resource: agentmemory://observation/obs_mupox3zv_350c0ad396b9
tags: ["Slic3r Lua Project API", "Mesh:translate", "ConfigBox", "BedInstRef", "Biz::Emboss::create_mesh", "emboss_svg", "load_stl", "commandrun"]
timestamp: 2026-10-01T15:29:50.180408+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

A grep of ProjectApi.cpp exposed the Lua API surface for mesh transforms, config boxes, hardware tools, bed/tool presets, project operations, and object/geometry creation plus emboss/load/font helpers. It also identified two Biz::Emboss::create_mesh call sites, which is useful for tracing embossing and mesh generation behavior.

## Facts
- Command ran grep in /tmp/PS for Lua Project API symbols in src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp.
- Mesh doc declarations appear at lines 686-690: Mesh:translate(x, y, z) and Mesh:bounds().
- ConfigBox declarations at lines 704-709 include ConfigBox:value(name) and ConfigBox:set(name, value); HwToolConfig has feature(name) and nozzle_diameter() at lines 748-756.
- BedInstRef declarations at lines 782-792 cover printer_config, printer_presets, print_presets, tool_print_presets(tool_idx), and material_presets(slot_idx).
- ProjectApi declarations at lines 865-879 include add_object(def), insert_layer_custom_gcode(bed_inst_ref, z_depth, gcode), clear_layer_custom_steps(bed_inst_ref), and current_bed().
- api constructors and helpers at lines 907-1041 include make_cube, make_sphere, make_cylinder, make_cone, make_tetrahedron, make_prism, make_frustum, make_frustum_dowel, make_pyramid, make_snap, make_torus, emboss_svg(path, depth), load_stl(path), fonts, get_default_font, get_font(name), and emboss_text(opts).
- Biz::Emboss::create_mesh is called at lines 512 and 574 in the same file.

## Concepts
- Slic3r Lua Project API
- Mesh:translate
- ConfigBox
- BedInstRef
- Biz::Emboss::create_mesh
- emboss_svg
- load_stl

## Files
- `/tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 3 · Confidence: 1_
