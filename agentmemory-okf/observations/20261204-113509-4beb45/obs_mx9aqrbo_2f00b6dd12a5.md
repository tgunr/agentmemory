---
type: file_write
title: Inlay topology investigation report (read-only)
description: Quantitative raster analysis of DXF inlay/backing regions across Floral/Circular designs
resource: agentmemory://observation/obs_mx9aqrbo_2f00b6dd12a5
tags: ["inlay topology", "DXF SPLINE flattening", "depth-based region classification", "panel backing", "browser-compatible raster classifier", "file_write"]
timestamp: 2026-12-04T18:07:47.412330+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 8
confidence: 1
---
# Summary

A read-only raster/DXF topology investigation was conducted across six designs. It quantified backing vs candidate-inlay regions using depth-based classification and found the current implementation conflates panel backing with cutouts, while DXF metadata alone cannot distinguish inlay/void/material. Results and a browser-compatible prototype classifier are recorded for follow-up with the user.

## Facts
- Current code in /alpha/sites/cc/designs/index.php marks every non-edge white component of at least 8 pixels as inlay, including the panel backing enclosed by the closed outline
- In solid/random modes, original dark strokes are mapped to gold rather than black
- Reference image treatment: black scrollwork/dividers around brightly colored compartments, dark charcoal outside; 13 prototype looks more black-background-dominant, needs user review
- Cached PNGs are 400x786 (not 1000px); margins included in percentages
- Depth-2 region is likely backing; depth-4 regions are candidate inlays (4-connectivity, threshold avg RGB>200, min 8px)
- Floral/Part1/Dxf/1.dxf: 121 valid enclosed regions (backing 164,535px/52.333%), 120 candidate inlays (77,688px/24.710%); 133 closed SPLINEs
- Floral/Part1/Dxf/10.dxf: 162 regions, backing 155,210px/49.367%, 161 inlays 90,361px/28.741%; 157 closed SPLINEs
- Floral/Part1/Dxf/11.dxf: 215 regions, backing 183,242px/58.283%, 214 inlays 63,524px/20.204%; 240 closed SPLINEs
- Floral/Part1/Dxf/12.dxf: 73 regions, backing 108,060px/34.370%, 72 inlays 153,474px/48.815%; two largest inlays 17.663% and 15.186% of raster preserved; synthetic 68.631% inlay also preserved
- Floral/Part1/Dxf/13.dxf: 219 regions, backing 159,527px/50.740%, 218 inlays 72,375px/23.020%; thresholds 150/200/240 yield 235/219/216 enclosed regions
- Circular/e101.dxf: 29 regions, backing 88,717px/38.506%, 28 inlays 30,744px/13.344%
- Sources 1 and 13: all entities on layer 1, ACI color 250; no HATCH or inlay/backing labels; outer frame handle 70 (in 1) / 15A (in 13), normalized area 100% of extents; one path nested inside another in 1
- DXF color/layer alone cannot establish whether a cut path is inlay, void, or material
- Flattening at 0.15 source units produced 6 invalid/self-intersecting polygons in 1, 26 in 13, 2 in 12
- Browser-compatible diagnostic classifier: browser_algorithm.cjs (Node/JS, grayscale bytes+dimensions+optional threshold, includeMask returns mask/labels/selected IDs); local prototype, not deployed, needs Node harness removal/adaptation
- Samples copied to local scratch; no production file edited

## Concepts
- inlay topology
- DXF SPLINE flattening
- depth-based region classification
- panel backing
- browser-compatible raster classifier

## Files
- `/alpha/sites/cc/designs/index.php`

_Importance: 8 · Confidence: 1_
