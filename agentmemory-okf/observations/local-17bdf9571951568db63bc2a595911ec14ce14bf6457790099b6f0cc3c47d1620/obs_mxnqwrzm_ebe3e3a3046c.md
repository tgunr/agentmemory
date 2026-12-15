---
type: FileRead
title: Read cost estimator module
description: /Users/davec/Desktop/DXF/cost/estimator.py
resource: agentmemory://observation/obs_mxnqwrzm_ebe3e3a3046c
tags: ["cost estimation model", "dataclasses", "complexity analysis", "material pricing", "machine rates", "fileread"]
timestamp: 2026-12-14T20:49:08.530510+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 5
confidence: 1
---
# Summary

The file estimator.py was read to understand the logic behind design cost calculations. The script integrates material costs, machine usage rates, and complexity-based multipliers into a final CostEstimate dataclass.

## Facts
- The module implements a cost estimation model for carltoncrafted.com designs.
- It uses material, size, DXF complexity, machine time, and labor to calculate costs.
- Constants include MACHINE_HOOKUP_RATE (xtool-p3: $25/hr, onefinity-foreman: $45/hr) and LABOR_RATE_HR ($65/hr).
- Markup is set to 35% by default (MARKUP_PCT = 0.35).
- Complexity analysis is performed via analyze_complexity(dxf_path).

## Concepts
- cost estimation model
- dataclasses
- complexity analysis
- material pricing
- machine rates

## Files
- `/Users/davec/Desktop/DXF/cost/estimator.py`

_Importance: 5 · Confidence: 1_
