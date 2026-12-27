---
type: Error
title: composite.py fails with numpy broadcast shape mismatch
description: Shape (660,678) cannot broadcast into (660,728) at line 39
resource: agentmemory://observation/obs_mxmbgxyb_569b57a0da80
tags: ["numpy broadcasting", "image compositing", "array slicing", "error"]
timestamp: 2026-12-13T20:49:09.347996+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 4
confidence: 1
---
# Summary

The composite.py image composition script failed because the wing slice produces an array of shape (660,678) while the target canvas region expects (660,728). The mismatch suggests the slice bounds or wing dimensions are miscalculated relative to the canvas width.

## Facts
- Command: uv run -q --with pillow --with numpy python composite.py in /tmp/lp5
- Error at /private/tmp/lp5/composite.py line 39 inside build(), called from line 48
- ValueError: could not broadcast input array from shape (660,678) into shape (660,728)
- Offending assignment: canvas[:, cx + w:] = wing(slice(w - sr, w), wr)
- Exit code 1, duration 242ms

## Concepts
- numpy broadcasting
- image compositing
- array slicing

## Files
- `/tmp/lp5/composite.py`

_Importance: 4 · Confidence: 1_
