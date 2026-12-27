---
type: file_edit
title: Fix poly() result handling in gen_sym.py
description: Inner loop unpacked poly results incorrectly; treated as point pairs instead of shapes
resource: agentmemory://observation/obs_mun4g9bb_6f21a2cc53dc
tags: ["DXF lwpolyline generation", "Python iterable unpacking bug", "file_edit"]
timestamp: 2026-09-29T20:21:19.268597+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

The edit corrects a mismatch between how poly() results were consumed and what poly() actually returns. Previously the loop unpacked each result as two separate iterables (px, py), then only used px; the corrected loop treats each poly() result as a single shape of (x,y) points and passes it directly to add_lwpolyline.

## Facts
- File edited: /private/tmp/dxf-colorize-test/gen_sym.py
- Changed inner loop from `for px, py in (poly(...), poly(...))` to `for shape in (poly(...), poly(...))`
- Changed comprehension from `[(x, y) for x, y in px]` to `[(x, y) for x, y in shape]`
- poly() returns a shape (iterable of (x,y) points), not a (xs, ys) tuple
- Lint status: ok

## Concepts
- DXF lwpolyline generation
- Python iterable unpacking bug

## Files
- `/private/tmp/dxf-colorize-test/gen_sym.py`

_Importance: 4 · Confidence: 1_
