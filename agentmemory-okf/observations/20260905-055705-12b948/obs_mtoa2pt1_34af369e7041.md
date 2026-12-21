---
type: file_edit
title: Fix thickness input id and add default fallback in epoxy calculator
description: Patch to /tmp/epoxy_calc.html reading thicknessCustom instead of thickness
resource: agentmemory://observation/obs_mtoa2pt1_34af369e7041
tags: ["epoxy calculator", "DOM element id lookup", "parseFloat default fallback", "HTML input handling", "file_edit"]
timestamp: 2026-09-05T11:06:48.994702+00:00
source: agentmemory
session_id: 20260905_055705_12b948
importance: 4
confidence: 1
---
# Summary

A patch corrected the epoxy calculator's thickness lookup to use the element id `thicknessCustom` instead of the non-existent `thickness`, and added a default value of 0.125 to prevent NaN results when the input is blank. This keeps area/density/resin percentage calculations consistent with the custom-thickness input control.

## Facts
- Changed `parseFloat(document.getElementById('thickness').value)` to `parseFloat(document.getElementById('thicknessCustom').value) || 0.125`
- Adds fallback default thickness of 0.125 when the field is empty or non-numeric
- Modified file resolved to /private/tmp/epoxy_calc.html
- Lint skipped: no linter configured for .html files
- Surrounding logic computes `area` from an area input or a custom branch, then reads density (default 31.64) and resinPct, writing resinPct.toFixed(1) + '%' to element resinPctVal

## Concepts
- epoxy calculator
- DOM element id lookup
- parseFloat default fallback
- HTML input handling

## Files
- `/private/tmp/epoxy_calc.html`
- `/tmp/epoxy_calc.html`

_Importance: 4 · Confidence: 1_
