---
type: CommandRun
title: DXF border probe via SSH on pve.root
description: Verified 5 DXF files for closed-border integrity using shapely polygonize and buffer checks
resource: agentmemory://observation/obs_mx9k9qc4_8f6fa898b56f
tags: ["DXF border integrity verification", "shapely polygonize_full", "ezdxf spline flattening", "hermes_verify_panel_audit_dxf_v2", "commandrun"]
timestamp: 2026-12-04T22:34:29.140624+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 5
confidence: 1
---
# Summary

A border integrity probe was run remotely on pve.root to check whether spline-based DXF outlines form closed regions. For all five DXF files, neither an epsilon buffer nor a 2x flatten-tolerance buffer fully covered the polygonized union, indicating persistent gaps in the borders. Significant outside lengths and many small parts confirm the shapes are not watertight, which matters for panel rendering/audit workflows.

## Facts
- Executed inline Python over SSH on pve.root using /opt/panelrender-venv/bin/python; exit code 0, duration 4.62s
- Files checked: Geometric/100.dxf, Tree_Art/224-15.dxf, Tree_Art/224-20.dxf, Tree_Art/224-21.dxf, Tree_Art/DXF/224-8.dxf
- All files: buffer_eps_covers=False and buffer_2flat_covers=False, meaning borders are not fully closed even at tolerance buffers
- Geometric/100.dxf: 228 parts, largest_area 681.912, outside_len 1660.74
- Tree_Art/224-15.dxf: 199 parts, largest_area 31679.84, outside_len 11858.38
- Tree_Art/224-20.dxf: 314 parts, largest_area 31170.69, outside_len 12066.27
- Tree_Art/224-21.dxf: 93 parts, largest_area 44054.50, outside_len 11367.04
- Tree_Art/DXF/224-8.dxf: 205 parts, largest_area 36031.27, outside_len 12902.88
- Script uses ezdxf, shapely (LineString, Polygon, unary_union, polygonize_full), and hermes_verify_panel_audit_dxf_v2
- Pipeline: flatten splines -> drop consecutive numeric samples -> cluster endpoints -> build LineStrings -> polygonize -> compare largest ring vs union

## Concepts
- DXF border integrity verification
- shapely polygonize_full
- ezdxf spline flattening
- hermes_verify_panel_audit_dxf_v2

## Files
- `/tmp/hermes-verify-panel-audit-dxf-results-v2.json`
- `/opt/panelrender-venv/bin/python`

_Importance: 5 · Confidence: 1_
