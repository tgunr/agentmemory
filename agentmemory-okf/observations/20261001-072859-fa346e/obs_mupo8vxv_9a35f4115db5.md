---
type: FileRead
title: PrusaSlicer macro language documentation (2.6.0-alpha6 features)
description: Read /tmp/macro_raw.md containing PrusaSlicer custom G-code interpreter docs
resource: agentmemory://observation/obs_mupo8vxv_9a35f4115db5
tags: ["PrusaSlicer macro language", "custom G-code interpreter", "local and global variables", "printer state exchange", "special variables", "helper functions", "PrusaSlicer 2.6.0-alpha6", "fileread"]
timestamp: 2026-10-01T15:11:00.015790+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Read a raw markdown file documenting PrusaSlicer's macro/custom G-code language, focusing on new features introduced in 2.6.0-alpha6. The content covers variable declaration and assignment, type coercion rules, special printer-state variables for position and extruder state exchange, new helper functions, and backward-compatibility warnings for 3MF files. The document is truncated mid-example.

## Facts
- Documentation source: Prusa Knowledge Base article on macros
- Custom local and global variables newly supported in 2.6.0-alpha6
- Printer state exchange between custom G-code and slicing engine newly possible
- Multiple expressions may be placed in a single {} block separated by semicolons
- New helper functions: interpolate_table(), one_of(), size(), empty()
- New placeholders added for accessing amount of material extruded
- 3MF produced with new G-code interpreter features fails to slice on older PrusaSlicer versions
- Variable definition syntax: (global|local) variable_name = (scalar_expression|vector_variable|array_expr|initializer_list)
- array_expr := repeat(repeat_cnt, value); initializer_list := (value, value, value, ...)
- Assignment syntax: variable_name = (scalar_expression|vector_variable|array_expr|initializer_list)
- Type rules: mixing ints and floats converts ints to floats; any string element converts all to strings
- A newly declared variable must not override an existing variable
- Duplicate (global|local) definition is treated as assignment; cannot change type or scope
- Special variable position (read/write): 3-element vector (X, Y, Z) of current G-code position
- Special variable zhop (read-only): initial z-hop value
- Special variable e_position (read/write): absolute E position, only with absolute extruder addressing
- Special variable e_retracted (read/write): current retraction state
- Special variable e_restart_extra (read/write): planned extra extruder priming after deretraction
- Example block demonstrates extra retraction using local variables and e_retracted[current_tool]

## Concepts
- PrusaSlicer macro language
- custom G-code interpreter
- local and global variables
- printer state exchange
- special variables
- helper functions
- PrusaSlicer 2.6.0-alpha6

## Files
- `/tmp/macro_raw.md`

_Importance: 5 · Confidence: 1_
