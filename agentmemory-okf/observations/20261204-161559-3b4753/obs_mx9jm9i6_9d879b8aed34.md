---
type: discovery
title: SVG cut screening skill retrieved via skill_view
description: skill_view for svg-cut-screen CNC/laser SVG screening workflow
resource: agentmemory://observation/obs_mx9jm9i6_9d879b8aed34
tags: ["SVG screening", "CNC laser cutting", "svgelements parsing", "Shapely contour validation", "SVG cut screening", "discovery"]
timestamp: 2026-12-04T22:16:14.238407+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 5
confidence: 1
---
# Summary

A skill_view call returned the svg-cut-screen skill definition, which provides a non-destructive workflow for screening SVG and raster artwork for CNC or laser cutting issues. The skill covers geometry parsing, curve flattening, closed contour validation, red-flag content detection, raster peer matching, and manifest fingerprinting with SHA256 verification. No sources are modified; only scratch artifacts are saved.

## Facts
- Skill name: svg-cut-screen, version 1.0.0, author Hermes Agent, license MIT
- Tags: svg, cnc, laser, screening; related skills: dxf-vector-files, vectric-cam
- Path: cnc-cam/svg-cut-screen/SKILL.md; skill dir: /Users/davec/.hermes/skills/cnc-cam/svg-cut-screen
- Workflow uses svgelements.SVG.parse with reify=True, Shapely contour validation, raw XML inspection for images/use/clipping/masks
- Readiness status: available, setup_needed: false, success: true

## Concepts
- SVG screening
- CNC laser cutting
- svgelements parsing
- Shapely contour validation
- SVG cut screening

## Files
- `cnc-cam/svg-cut-screen/SKILL.md`

_Importance: 5 · Confidence: 1_
