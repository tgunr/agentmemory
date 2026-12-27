---
type: file_edit
title: Add domain signal keywords to opportunity scanner heuristic
description: Patch to model_client.py for lead qualification filtering
resource: agentmemory://observation/obs_mxw2bkbu_87160dd3227f
tags: ["opportunity scanner", "lead detection", "keyword heuristics", "domain signals", "rule-based classification", "Python", "file_edit"]
timestamp: 2026-12-20T16:30:43.626245+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 5
confidence: 1
---
# Summary

A patch added a _DOMAIN_SIGNALS keyword tuple to the opportunity scanner's heuristic model client. The tuple is intended to help distinguish relevant trades or automation requests from generic questions. The edit completed successfully and lint passed.

## Facts
- Patch succeeded on /home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/model_client.py with lint status ok.
- Added a module-level tuple named _DOMAIN_SIGNALS immediately after _WORKFLOW_WORDS.
- _DOMAIN_SIGNALS includes CNC, laser, DXF, SVG, G-code/GCODE, toolpath, cabinet, cut list, sign, vinyl, kerf, router, spindle, post processor, VCarve, Aspire, LightBurn, Glowforge, xTool, nesting, nest, millwork, engrave, cut file, vector, automate, automation, workflow, spreadsheet, batch, macro, script, quote, STL, 3D print, PrusaSlicer, epoxy, inlay, controller, and GRBL.
- The accompanying comment says these words tie an item to the trades or skills the scanner sells into and that without one a generic question such as best pizza is not a lead.

## Concepts
- opportunity scanner
- lead detection
- keyword heuristics
- domain signals
- rule-based classification
- Python

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/model_client.py`

_Importance: 5 · Confidence: 1_
