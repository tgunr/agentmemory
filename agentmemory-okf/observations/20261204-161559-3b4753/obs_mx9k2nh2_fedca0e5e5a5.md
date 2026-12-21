---
type: CommandRun
title: DXF visualstyle audit test fails with red status
description: SSH command ran DXF topology tests via panelrender venv on pve.root
resource: agentmemory://observation/obs_mx9k2nh2_fedca0e5e5a5
tags: ["DXF structural audit", "panel render verification", "unittest assertion failure", "commandrun"]
timestamp: 2026-12-04T22:28:58.838158+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 5
confidence: 1
---
# Summary

A remote SSH test command executed a DXF audit test suite inside the panelrender virtualenv on pve.root. The single test test_visualstyle_only_audit_repairs_are_metadata_warnings failed because the DXF structural audit returned status 'red' instead of the expected 'no_issue_detected', reporting an unverified in-memory fix that removed an invalid ACAD_PROXY_OBJECT from an ACAD_VISUALSTYLE dictionary expecting VISUALSTYLE type.

## Facts
- Command: ssh pve.root 'env PYTHONDONTWRITEBYTECODE=1 PYTHONPATH=/tmp/hermes-verify-panel-audit-deps:/tmp /opt/panelrender-venv/bin/python /tmp/hermes-verify-panel-audit-dxf-tests-v2.py DxfNumericsAndTopology.test_visualstyle_only_audit_repairs_are_metadata_warnings'
- Test: test_visualstyle_only_audit_repairs_are_metadata_warnings in class DxfNumericsAndTopology
- AssertionError: expected status 'no_issue_detected', got 'red'
- DXF structural audit found 0 errors, 1 proposed in-memory fix; unverified fix removed invalid type ACAD_PROXY_OBJECT(#2F) from DICTIONARY(#2A)<ACAD_VISUALSTYLE>, expected type VISUALSTYLE
- Task ID: sa-0-5807cddf, tool call ID: call_Dp4HKcoC62aUTAVKflpQbqJQ, duration 865ms

## Concepts
- DXF structural audit
- panel render verification
- unittest assertion failure

## Files
- `/tmp/hermes-verify-panel-audit-dxf-tests-v2.py`

_Importance: 5 · Confidence: 1_
