---
type: file_edit
title: Update resin percentage calculation logic
description: Refactor epoxy_calc.html to derive resin percentage from custom ratio
resource: agentmemory://observation/obs_mtoas0i1_6d4ca29460a2
tags: ["DOM manipulation", "mathematical formula implementation", "epoxy mixing ratio", "file_edit"]
timestamp: 2026-09-05T11:26:29.254569+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 5
confidence: 1
---
# Summary

The resin percentage calculation was refactored to be a derived value based on a custom ratio rather than a direct input value. This ensures consistency between the mixing ratio and the displayed percentage in the epoxy calculator.

## Facts
- Removed dependency on 'resinPct' input value for the calculation.
- Introduced 'ratioCustom' input element to drive the percentage calculation.
- Calculation formula changed to: (ratio / (ratio + 1)) * 100.
- Maintained fallback values for thickness (0.125) and density (31.64).

## Concepts
- DOM manipulation
- mathematical formula implementation
- epoxy mixing ratio

## Files
- `/tmp/epoxy_calc.html`

_Importance: 5 · Confidence: 1_
