---
type: FileRead
title: Viewed skill: svg-cut-screen
description: SVG/CNC/laser screening workflow skill definition
resource: agentmemory://observation/obs_mxi1uyid_1d98b0d6a4ff
tags: ["SVG screening", "CNC laser cut validation", "svgelements", "Shapely contour analysis", "manifest fingerprinting", "fileread"]
timestamp: 2026-12-10T21:09:02.389885+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

Loaded the svg-cut-screen skill definition, which prescribes a non-destructive screening workflow for SVG/raster artwork before CNC/laser cutting. It covers independent path validation, transformed geometry parsing, curve flattening and Shapely contour checks, raw XML inspection, raster peer matching, and manifest fingerprinting with concurrency safety.

## Facts
- Skill name: svg-cut-screen, version 1.0.0, author Hermes Agent, MIT license
- Path: /Users/davec/.hermes/skills/cnc-cam/svg-cut-screen/SKILL.md
- Tags: svg, cnc, laser, screening; related skills: dxf-vector-files, vectric-cam
- Readiness: available; no missing env vars, commands, or credentials
- Validate SVG path data independently; svgelements can silently discard malformed trailing text even with on_error='raise'; mark unsupported compact arc syntax unverified
- Parse geometry via svgelements.SVG.parse(..., reify=True, on_error='raise'); split subpaths on Move; recognize Close segment or coincident endpoints; test nested translate/scale against independently calculated bounds
- Adaptive curve flattening with reported limits; check closed contours with Shapely; distinguish open/invalid from incomplete/unsupported; viewport rectangle is not a cut border; largest containing contour is border candidate only; never certify 1/8-inch clearance before final panel dimensions known
- Inspect raw XML separately for embedded images, use, clipping, masks, visibility, unsupported content; red/unverified even if parser returns vectors; standard SVG DOCTYPE alone is not a geometry error; reject entity declarations before parsing
- Match raster peers by exact same-directory, case-sensitive stem against actual SVG/DXF files; preserve unique peer keys; flag zero or multiple matches
- Fingerprint manifest entries by exact category-relative source filenames including extension; re-enumerate and verify every key/SHA256 immediately before merging; rerun affected screening if changed; save only scratch artifacts, never modify sources

## Concepts
- SVG screening
- CNC laser cut validation
- svgelements
- Shapely contour analysis
- manifest fingerprinting

## Files
- `/Users/davec/.hermes/skills/cnc-cam/svg-cut-screen/SKILL.md`

_Importance: 5 · Confidence: 1_
