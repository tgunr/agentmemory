---
type: discovery
title: Measured dark regions in 5 panel thumbnail images
description: Browser-based flood-fill analysis on carltoncrafted.com panel thumbnails
resource: agentmemory://observation/obs_mx99r0bd_7b6976d606cd
tags: ["image analysis", "flood fill connected components", "panel thumbnails", "discovery"]
timestamp: 2026-12-04T17:39:59.449109+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 4
confidence: 1
---
# Summary

Measured panel thumbnail images to quantify enclosed dark regions (lines/engravings) versus background. Each image's dominant region is the panel outline spanning most of the canvas; smaller enclosed regions are interior details. Lotus image used a lower threshold (22) and produced many more regions (285) due to finer strokes.

## Facts
- Site: https://carltoncrafted.com/designs/?cat=Floral; session carlton-prod-regression
- Floral/Part1/Dxf/1.dxf.png: 400x786, threshold 55, 121 dark regions; largest 52.33% (164535 px, bbox [12,22,388,763])
- Floral/13.dxf.png: 400x933, threshold 55, 65 regions; largest 68.99% (257470 px, bbox [12,27,388,906])
- Floral/Lotus_Flower/loto.svg.png: 1000x711, threshold 22, 285 regions; largest 20.24% (143939 px, bbox [347,1,649,709])
- Geometric/1.dxf.png: 400x933, threshold 55, 94 regions; largest 50.4% (188104 px, bbox [12,27,388,906])
- Circular/e101.dxf.png: 480x480, threshold 55, 29 regions; largest 38.51% (88717 px, bbox [14,14,465,465])
- Algorithm: flood-fill connected components of pixels with brightness deficit above threshold; excludes components touching image edge (background); sorts by size descending

## Concepts
- image analysis
- flood fill connected components
- panel thumbnails

_Importance: 4 · Confidence: 1_
