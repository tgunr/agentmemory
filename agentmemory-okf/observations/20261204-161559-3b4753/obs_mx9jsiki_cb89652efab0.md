---
type: CommandRun
title: Diagnosed DXF SPLINE simplicity failures with remote ezdxf audit
description: Remote Python audit of Art_Nouveau/1149.dxf and Art_Nouveau/24.dxf splines
resource: agentmemory://observation/obs_mx9jsiki_cb89652efab0
tags: ["DXF SPLINE", "ezdxf flattening", "Shapely LineString is_simple", "floating-point tolerance", "duplicate point removal", "geometric validation", "commandrun"]
timestamp: 2026-12-04T22:21:05.922640+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 6
confidence: 1
---
# Summary

A remote script flattened DXF SPLINEs and tested Shapely simplicity after collapsing points closer than a floating-point tolerance. Several Art_Nouveau splines were non-simple due to duplicate closing points, but one handle remained non-simple with no points removed and a nonzero endpoint distance, indicating additional geometric causes need inspection.

## Facts
- The execute_code task ran Python remotely over SSH to pve.root using /opt/panelrender-venv/bin/python and imported ezdxf, shapely.geometry.LineString, and hermes_verify_panel_audit_dxf.ROOT.
- It read /tmp/hermes-verify-panel-audit-dxf-results.json and inspected flattened SPLINE geometry with tolerance eps from each result.
- Art_Nouveau/1149.dxf had floating_point_tolerance 3.637978807091713e-12; handles 48, 49, and 4A had 425, 214, and 138 flattened points, removed 4 near-duplicate points each, and changed from non-simple to simple with first-last distance 0.0.
- Art_Nouveau/24.dxf had floating_point_tolerance 9.094947017729282e-13; handle 71 had 21 points, removed 4 near-duplicate points, and changed from non-simple to simple with first-last distance 0.0, while handle 74 had 45 points, removed 0 points, remained non-simple, and had first-last distance 0.8625000000000007; the captured output was truncated.
- Zero-length or near-zero consecutive coordinates explained several simplicity failures, but handle 74 shows deduplication alone is insufficient because it had no removals and a nonzero endpoint distance.

## Concepts
- DXF SPLINE
- ezdxf flattening
- Shapely LineString is_simple
- floating-point tolerance
- duplicate point removal
- geometric validation

## Files
- `/tmp/hermes-verify-panel-audit-dxf-results.json`

_Importance: 6 · Confidence: 1_
