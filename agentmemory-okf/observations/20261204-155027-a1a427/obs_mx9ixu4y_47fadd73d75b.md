---
type: CommandRun
title: DXF panel audit nested-circle test assertion failed
description: Remote verification on 10.1.2.1 via /opt/panelrender-venv/bin/python exited 1
resource: agentmemory://observation/obs_mx9ixu4y_47fadd73d75b
tags: ["DXF panel audit", "nested contour detection", "CAD geometry validation", "LWPOLYLINE self-intersection", "circle polygonization and open path dangle detection", "SSH remote test harness", "Python venv execution", "assertion-based test failure", "commandrun"]
timestamp: 2026-12-04T21:57:14.578359+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 7
confidence: 1
---
# Summary

The remote DXF panel audit verification suite failed on the 'nested' case: two concentric circles centered at (5,5) with radii 2 and 1 did not produce the expected 'nested' detection phrase; instead the audit reported one near-unjoined endpoint pair at 8.88e-16 distance and no repair. All other adversarial geometry cases (border gap, loose line, duplicate circle, self-intersection, crossing circles, unsupported TEXT, non-planar geometry) were correctly flagged red, pointing to a likely bug in nested-contour detection for pure-circle geometry where circles may not be treated as closed polygonized contours.

## Facts
- Command scp'd /tmp/hermes-verify-panel-audit-dxf.py and /tmp/hermes-verify-panel-audit-dxf-tests.py to root@10.1.2.1:/tmp/, then ran the tests with TMPDIR=/tmp and PYTHONPATH=/tmp/hermes-verify-panel-audit-deps using /opt/panelrender-venv/bin/python.
- Test run exited 1 with AssertionError at /tmp/hermes-verify-panel-audit-dxf-tests.py line 31 inside run().
- Nested case: doc(); m.add_circle((5,5),2); m.add_circle((5,5),1); run('nested',d,'red','nested'); expected 'nested' phrase but actual output lacked it.
- Actual nested output: 'Open/unpolygonized paths: 1 dangle(s), 0 cut edge(s); endpoints [[[7.0, 5.0], [7.0, 4.999999999999999]]] | Near but unjoined endpoints (1), distances/points [(8.881784197001252e-16, (7.0, 5.0), (7.0, 4.999999999999999))]; no repair applied'
- Other cases were flagged red as expected: border-gap (4 dangles), no-inlay (no distinct closed internal contour), loose-line (1 dangle at 2.0,2.0 to 4.0,2.0), duplicate-circle (6.2828897517 repeated source units), self-intersection (LWPOLYLINE 33, branch/cross/touch nodes, overlapping/nested contours), crossing-circles (2 branch nodes near (5.000047701305701, 6.731934017728205) and (5.000047701305701, 3.2680659822717946)), unsupported-text (1 TEXT entity), nonplanar (Z span 1).
- line-joined-border reported no_issue_detected.

## Concepts
- DXF panel audit
- nested contour detection
- CAD geometry validation
- LWPOLYLINE self-intersection
- circle polygonization and open path dangle detection
- SSH remote test harness
- Python venv execution
- assertion-based test failure

## Files
- `/tmp/hermes-verify-panel-audit-dxf.py`
- `/tmp/hermes-verify-panel-audit-dxf-tests.py`
- `/tmp/hermes-verify-panel-audit-deps`
- `/opt/panelrender-venv/bin/python`
- `root@10.1.2.1:/tmp/hermes-verify-panel-audit-dxf.py`
- `root@10.1.2.1:/tmp/hermes-verify-panel-audit-dxf-tests.py`

_Importance: 7 · Confidence: 1_
