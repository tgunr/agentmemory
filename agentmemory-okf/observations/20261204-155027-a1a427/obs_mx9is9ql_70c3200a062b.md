---
type: CommandRun
title: Remote DXF audit test fails on add_closed_spline AttributeError
description: SCP/SSH execution of hermes-verify-panel-audit tests on root@10.1.2.1 exited with code 1
resource: agentmemory://observation/obs_mx9is9ql_70c3200a062b
tags: ["DXF audit verification", "ezdxf Modelspace API", "SSH/SCP remote test execution", "panel render validation", "commandrun"]
timestamp: 2026-12-04T21:52:54.861509+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

A remote DXF panel audit test suite was deployed via SCP and executed over SSH on 10.1.2.1. Several geometric audit checks flagged issues (open paths, duplicate/overlapping linework, self-intersections, non-coplanar geometry), but the run ultimately crashed with an AttributeError because the ezdxf Modelspace object lacks add_closed_spline, suggesting add_open_spline instead. This indicates an API mismatch in the test script that must be fixed before audit validation can complete.

## Facts
- Command copied two Python files to root@10.1.2.1:/tmp and ran the test suite via SSH with PYTHONPATH=/tmp/hermes-verify-panel-audit-deps and /opt/panelrender-venv/bin/python
- Duration: 1493 ms, exit code: 1, status: error
- Multiple audit checks reported red status: border-gap, no-inlay, loose-line, duplicate-circle, self-intersection, crossing-circles, unsupported-text, nonplanar, nested
- Checks passing: line-joined-border, arc-and-line, polyline-2d (all no_issue_detected)
- Fatal Python error: AttributeError: 'Modelspace' object has no attribute 'add_closed_spline'; suggestion: add_open_spline
- Error occurred at line 36 of /tmp/hermes-verify-panel-audit-dxf-tests.py calling doc().add_closed_spline with degree=3

## Concepts
- DXF audit verification
- ezdxf Modelspace API
- SSH/SCP remote test execution
- panel render validation

## Files
- `/tmp/hermes-verify-panel-audit-dxf.py`
- `/tmp/hermes-verify-panel-audit-dxf-tests.py`

_Importance: 5 · Confidence: 1_
