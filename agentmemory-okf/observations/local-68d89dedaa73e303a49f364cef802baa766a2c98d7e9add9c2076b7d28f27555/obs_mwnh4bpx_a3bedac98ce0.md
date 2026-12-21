---
type: FileRead
title: Laser engraving proof measurement script
description: Python/PIL utility for measuring ink extents and stroke width on engraving proof images.
resource: agentmemory://observation/obs_mwnh4bpx_a3bedac98ce0
tags: ["Python 3", "Pillow/PIL image processing", "laser engraving proof measurement", "image thresholding", "horizontal ink band detection", "millimetre coordinate conversion", "stroke width measurement", "fileread"]
timestamp: 2026-11-19T11:35:22.193966+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 3
confidence: 1
---
# Summary

The loaded script automates measurement of laser-engraving proof PNGs by thresholding ink, detecting horizontal text and ink bands, and reporting positions and stroke widths in millimetres. It is useful for checking whether engraving detail is limited by the laser spot or by visual resolution.

## Facts
- scripts/measure_proof.py is a Python 3 script that measures a laser-engraving proof PNG in millimetres; usage is python3 measure_proof.py proof.png [card_w_mm card_h_mm].
- It converts pixels to millimetres using image DPI, defaulting to 600 when DPI is absent or zero, with scale SC = dpi / 25.4; optional card width and height arguments override image-derived dimensions.
- Thresholding is essential: a dark card can be about 18/255, so raw getbbox may treat the whole image as ink; THRESH = 110 and analysis uses a thresholded grayscale copy with 255 for luminance greater than 110 and 0 otherwise.
- It finds rows containing ink, forms horizontal bands, discards bands thinner than 0.3 mm, and merges bands separated by less than BAND_GAP_MM = 0.6 mm.
- It prints overall margins L/R/T/B and per-band y range, left/right extents, band height printed as capH, and thinnest horizontal ink run in millimetres; thin uses sampled rows with step max(1, band_height_px // 12).
- The script advises comparing thin against the IR laser spot size of 0.03 mm; if thin is far above spot size, the reader's eye is the limiting factor rather than the machine.

## Concepts
- Python 3
- Pillow/PIL image processing
- laser engraving proof measurement
- image thresholding
- horizontal ink band detection
- millimetre coordinate conversion
- stroke width measurement

## Files
- `scripts/measure_proof.py`

_Importance: 3 · Confidence: 1_
