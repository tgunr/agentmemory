---
type: Error
title: Image compositing failed with NumPy broadcast mismatch
description: composite.py aborted while assembling a 3366 x 660 canvas before sips could inspect the output
resource: agentmemory://observation/obs_mxmbf8nu_6e07e5b5918e
tags: ["NumPy broadcasting", "image compositing", "Pillow", "slice assignment shape mismatch", "sips image metadata", "error"]
timestamp: 2026-12-13T20:47:49.914825+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 5
confidence: 1
---
# Summary

A terminal command tried to run composite.py with Pillow and NumPy to produce an image composite, then inspect 02_art_5x1.png with sips. The script printed canvas and wing metrics but crashed assigning a 678-pixel-wide wing slice into a 679-pixel-wide target region. This blocks image generation/inspection and requires correcting the slice dimensions or wing width.

## Facts
- Terminal command: cd /tmp/lp5 && uv run -q --with pillow --with numpy python composite.py && sips -g pixelWidth -g pixelHeight 02_art_5x1.png; it exited 1.
- Pre-error diagnostics: band 2009 x 660, interior 2009 x 660, edge darkness L/R/T/B 1.0 1.0 1.0 1.0, canvas 3366 x 660 ratio 5.1, wing 678 from 502 px of art edge.
- Failure at /private/tmp/lp5/composite.py line 52 in main: canvas[:, cx + w:] = wing_r[:, :W - (cx + w)].
- ValueError: could not broadcast input array from shape (660,678) into shape (660,679).

## Concepts
- NumPy broadcasting
- image compositing
- Pillow
- slice assignment shape mismatch
- sips image metadata

## Files
- `/private/tmp/lp5/composite.py`

_Importance: 5 · Confidence: 1_
