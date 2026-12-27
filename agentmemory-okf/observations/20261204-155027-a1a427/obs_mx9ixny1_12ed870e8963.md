---
type: file_edit
title: Replaced add_spline with add_open_spline in DXF test
description: Panel audit DXF tests on /private/tmp/hermes-verify-panel-audit-dxf-tests.py
resource: agentmemory://observation/obs_mx9ixny1_12ed870e8963
tags: ["DXF spline", "Python test patching", "add_open_spline", "file_edit"]
timestamp: 2026-12-04T21:57:06.553907+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

A patch tool modified a DXF verification test to switch from add_spline to add_open_spline and adjusted the control point list accordingly, likely to better match the closed-spline test intent. The edit succeeded with no lint errors.

## Facts
- Changed m.add_spline([(2,2),(3,2),(3,3),(2,3),(2,2)],degree=3) to m.add_open_spline([(2,2),(3,2),(3,3),(2,2)],degree=3)
- Test case name remains 'closed-spline' with assertion 'no_issue_detected'
- Patch applied successfully; lint status ok; resolved path /private/tmp/hermes-verify-panel-audit-dxf-tests.py

## Concepts
- DXF spline
- Python test patching
- add_open_spline

## Files
- `/private/tmp/hermes-verify-panel-audit-dxf-tests.py`

_Importance: 5 · Confidence: 1_
