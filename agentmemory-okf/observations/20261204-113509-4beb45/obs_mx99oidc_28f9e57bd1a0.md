---
type: FileRead
title: Read inlay index.php preview-mode canvas logic
description: File read of scratch inlay investigation index.php, lines 290 onward, truncated
resource: agentmemory://observation/obs_mx99oidc_28f9e57bd1a0
tags: ["JavaScript canvas image processing", "linear-light color compositing", "sRGB to linear conversion", "monochrome image validation", "low-contrast linework preview", "inlay preview", "fileread"]
timestamp: 2026-12-04T17:38:02.880363+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 2
confidence: 1
---
# Summary

This read exposed the client-side preview implementation in an inlay investigation page. It shows lightbox wiring and canvas-based monochrome rendering with linear-light gold compositing and low-contrast linework handling. The captured output is truncated, so later preview logic is not available.

## Facts
- read_file succeeded for /Users/davec/.hermes/cache/scratch/inlay_investigation/index.php with offset 290 and limit 135; output was truncated and included JavaScript from line 290 onward.
- The snippet wires a lightbox: closing sets active to null; .design elements call open on click; #lbClose calls close; clicking the backdrop closes only when the event target is the lightbox element.
- Preview mode reads #previewMode and #inlayColor, syncs #dialogInlayColor from #inlayColor, tracks [data-preview-mode] inputs, and defines a 16-color palette including #ff0000, #ff8000, #ffff00, #80ff00, #00c000, #00c080, #00ffff, #0080ff, #0000ff, #8000ff, #ff00ff, #ff80b0, #a0522d, #ffd700, #c0c0c0, and #ffffff.
- The code defines sRGB to linear and linear to sRGB helpers and builds a 256-entry gold lookup table for gold [212,175,55], compositing gold against black in linear light to keep antialiased and subpixel strokes from appearing too dark.
- render(source,style,choice) reads natural dimensions, rejects images larger than 4,000,000 pixels, draws the source on a white canvas, and reads ImageData into light and seen Uint8Array arrays, an Int32Array queue, regions, and a bad-pixel counter.
- It counts high-chroma pixels where max minus min channel exceeds 12, treats pixels with average brightness above 200 as light, and throws Non-monochrome preview when bad pixels exceed max(10, n*0.001).
- For sparse mostly white drawings with at least 50 ink pixels and at least 90 percent white, it computes a p99 darkness bin and sets goldGain to min(3.5, 200/p99) with lowContrast true, then notes enclosed regions in faint linework are detected using measured contrast.
- A comment states the result is only an approximate visual preview, not CAD geometry; output truncated before the rest of the preview logic.

## Concepts
- JavaScript canvas image processing
- linear-light color compositing
- sRGB to linear conversion
- monochrome image validation
- low-contrast linework preview
- inlay preview

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/index.php`

_Importance: 2 · Confidence: 1_
