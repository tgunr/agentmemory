---
type: Search
title: Search for color ramp constants and assign function in dxf-colorize
description: Located palette defaults and outline rendering parameters
resource: agentmemory://observation/obs_mun4em2u_9e0b4394e408
tags: ["color ramp palette", "outline rendering", "DXF colorization", "search"]
timestamp: 2026-09-29T20:20:02.500190+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

Searched the dxf-colorize script for palette constants and the assign function to understand how default color ramps and outline rendering parameters are wired together. Found the defaults defined around lines 171-174 and their usage sites in assign() and outline rendering.

## Facts
- RAMP_DEFAULT_STOPS = ['#1A237E', '#0091EA', '#64FFDA'] (indigo -> azure -> aqua)
- CYAN_OUTLINE = (0, 230, 210) (cyan with slight teal tint)
- OUTLINE_BG = (13, 17, 23) (near-black dark background)
- OUTLINE_DOMINANT_STOP = 2 (ramp color index dominating outline tint)
- assign(mode, items, palette_spec=None, args=None) defined at line 228
- RAMP_DEFAULT_STOPS used at line 292; CYAN_OUTLINE used at line 320; OUTLINE_BG used at line 471
- File: /Users/davec/usr/bin/dxf-colorize

## Concepts
- color ramp palette
- outline rendering
- DXF colorization

## Files
- `/Users/davec/usr/bin/dxf-colorize`

_Importance: 3 · Confidence: 1_
