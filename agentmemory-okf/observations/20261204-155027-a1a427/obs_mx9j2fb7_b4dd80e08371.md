---
type: file_edit
title: Add is_supported check before accessing DXF thickness attribute
description: Patch applied to /tmp/hermes-verify-panel-audit-dxf.py to guard thickness access
resource: agentmemory://observation/obs_mx9j2fb7_b4dd80e08371
tags: ["DXF entity attribute checking", "ezdxf is_supported", "Python patch", "file_edit"]
timestamp: 2026-12-04T22:00:48.643069+00:00
source: agentmemory
session_id: 20261204_155027_a1a427
importance: 5
confidence: 1
---
# Summary

A patch modified the width/thickness detection logic in a DXF panel audit script. The new condition adds `e.dxf.is_supported('thickness')` before calling `e.dxf.get('thickness',0)`, preventing errors on entities lacking thickness support. The patch was applied successfully and passed linting.

## Facts
- Changed condition from `has_width or e.dxf.get('thickness',0)!=0` to `has_width or (e.dxf.is_supported('thickness') and e.dxf.get('thickness',0)!=0)`
- Patch applied at line 84 in /private/tmp/hermes-verify-panel-audit-dxf.py
- Tool call succeeded with lint status ok; duration 34ms; task_id sa-0-b453da92
- Guards against DXF entities that do not support the thickness property

## Concepts
- DXF entity attribute checking
- ezdxf is_supported
- Python patch

## Files
- `/tmp/hermes-verify-panel-audit-dxf.py`

_Importance: 5 · Confidence: 1_
