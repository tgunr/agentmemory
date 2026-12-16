---
type: discovery
title: Designs Page Audit for carltoncrafted.com
description: Detailed analysis of design rendering and gold-on-black restyle requirements
resource: agentmemory://observation/obs_mxonhyxa_09245598da5d
tags: ["gold-on-black restyle", "opaque raster PNGs", "JS canvas gold renderer", "Look-Up Table (LUT)", "background-aware rendering", "discovery"]
timestamp: 2026-12-15T12:01:25.006125+00:00
source: agentmemory
session_id: local-20ba62804c6a97c0e92dba227197edb88747b27537c6cf690809421c65123e5f
importance: 7
confidence: 1
---
# Summary

Completed a comprehensive audit of the designs page to support a gold-on-black restyle. Identified that because assets are opaque PNGs, CSS filters are unusable, necessitating either a background-aware JS renderer fix or pre-generated gold PNGs.

## Facts
- Audited 227 total designs: 15 landing category cards and 212 category page designs.
- All 227 designs use opaque raster PNGs; zero SVGs or transparent rasters available.
- Landing category cards currently show black-on-white/coloured PNGs (defect: no recoloring applied).
- 206/227 designs successfully use an existing JS canvas gold renderer on category pages.
- 21 designs fall back to original colours; 71 designs have dark corners that invert incorrectly under the gold LUT.
- The gold LUT uses a #ffcf40 ramp.

## Concepts
- gold-on-black restyle
- opaque raster PNGs
- JS canvas gold renderer
- Look-Up Table (LUT)
- background-aware rendering

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_db00fc3f/designs-page-audit.md`

_Importance: 7 · Confidence: 1_
