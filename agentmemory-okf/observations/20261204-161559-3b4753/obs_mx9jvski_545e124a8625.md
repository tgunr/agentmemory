---
type: CommandRun
title: DXF audit regression tests for numeric tolerance and topology
description: Inline Python unittest fixtures for the panelrender DXF audit module
resource: agentmemory://observation/obs_mx9jvski_545e124a8625
tags: ["DXF audit", "ezdxf", "spline flattening", "numeric tolerance", "polygonization", "unittest fixtures", "commandrun"]
timestamp: 2026-12-04T22:23:38.850765+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 5
confidence: 1
---
# Summary

An inline regression suite was generated to validate DXF audit behavior around closed linework, spline endpoint roundoff, numeric coincidences, and genuine topology gaps. The tests check that negligible numeric noise is tolerated while real gaps remain red. This matters for keeping audit tolerances accurate and avoiding false positives or false negatives.

## Facts
- The tool input contains an inline Python script generating unittest fixtures for DXF audit regressions, intended to run with the panelrender virtualenv and audit dependencies on PYTHONPATH.
- The test loader imports the audit module dynamically using the AUDIT_MODULE environment variable, defaulting to hermes_verify_panel_audit_dxf_v2, and calls A.record with the filename synthetic.dxf and DXF file bytes.
- Tests build DXF documents with ezdxf, add lines, closed lwpolylines, splines, circles, and temporary .dxf files in /tmp, then save and audit each document.
- A closed rectangular lwpolyline with inlay is expected to return status no_issue_detected and empty reasons, with metrics screen_scope containing not certified and finished size, floating_point_tolerance positive and no greater than flatten_tolerance times 1.00000001e-6.
- A spline test with roundoff expects numeric_endpoint_adjustments greater than zero and max_numeric_endpoint_adjustment no greater than floating_point_tolerance.
- Separate paths with a 2e-14 endpoint gap are expected to join and pass with positive numeric endpoint adjustments, while a 1e-10 gap is expected to be red with reasons Open/unpolygonized and Near but unjoined.
- A large border gap of 1e-6 is expected to remain red with Open/unpolygonized, and a separate test checks that duplicate points and ULPs in a valid flattened spline are not errors.
- The docstring states all files are independent scratch fixtures, never the gallery sources.

## Concepts
- DXF audit
- ezdxf
- spline flattening
- numeric tolerance
- polygonization
- unittest fixtures

_Importance: 5 · Confidence: 1_
