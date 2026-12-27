---
type: CommandRun
title: Analyzed DXF entity control points via ezdxf
description: Python script inspected spline entities in a DXF file at Hermes composer-images path
resource: agentmemory://observation/obs_muldphlk_685b200297d5
tags: ["ezdxf DXF entity analysis", "control points", "spline entities", "commandrun"]
timestamp: 2026-09-28T15:04:54.100716+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

A Python script using ezdxf read a DXF file and analyzed its 96 spline entities, reporting control point counts, unique start points, and bounding ranges. The data shows most entities are large splines with high control point counts, suggesting complex geometry in the source image conversion.

## Facts
- File path: /Users/davec/Library/Application Support/Hermes/composer-images/1_62765c.png
- 96 total entities in modelspace
- Control point count distribution: min 4, max 3208, average 293.58
- 4 small splines (<=20 control points), 92 large splines (>20 control points)
- X range: -132.1089 to -103.6089; Y range: 8.2361 to 76.4862
- Most common start point (-125.51, 25.76) appears twice
- Command exit code 0, no error

## Concepts
- ezdxf DXF entity analysis
- control points
- spline entities

## Files
- `/Users/davec/Library/Application Support/Hermes/composer-images/1_62765c.png`

_Importance: 5 · Confidence: 1_
