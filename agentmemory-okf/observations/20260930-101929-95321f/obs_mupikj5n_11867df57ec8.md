---
type: CommandRun
title: Inspected gcode layer-change and startup toolchange regions
description: sed extraction from /tmp/multiboard/input.gcode
resource: agentmemory://observation/obs_mupikj5n_11867df57ec8
tags: ["G-code", "layer change", "MBL (mesh bed leveling)", "tool change", "3D printing", "purge", "pressure advance", "commandrun"]
timestamp: 2026-10-01T12:32:05.609724+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 4
confidence: 1
---
# Summary

The agent extracted two regions of input.gcode to analyze print behavior: an overhang perimeter layer change at Z6.6 with wipe and retract moves, and the startup sequence containing tool 4 homing, mesh bed leveling (MBL) probing, temperature ramping, and nozzle purge routines. This informs understanding of layer-change gcode and startup toolchange logic for the multiboard printing setup.

## Facts
- Ran sed on /tmp/multiboard/input.gcode to print lines 25075-25135 (idx31 block head) and 2240-2335 (startup toolchange region)
- idx31 block: LAYER_CHANGE at Z:6.6, HEIGHT:0.4, wipe/retract sequence, TYPE:Overhang perimeter with WIDTH ~0.85, ends with M73 Q50 S9
- Startup region: M217 Z2 toolchange z hop, M140 S80 bed temp, T4 tool selection, M84 E, G28 Z, MBL probing via G29 G/P9/P1/P3.2/P3.13/A, purge initial tool routine, M591 R, M572 S0.032 pressure advance, M142 S36 heatbreak target, M109 S240 T4
- Both sections use semicolon comments and standard RepRap-style G-code commands

## Concepts
- G-code
- layer change
- MBL (mesh bed leveling)
- tool change
- 3D printing
- purge
- pressure advance

## Files
- `/tmp/multiboard/input.gcode`

_Importance: 4 · Confidence: 1_
