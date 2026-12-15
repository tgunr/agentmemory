---
type: CommandRun
title: OCR text extraction from dashboard screenshot
description: Using Swift and Apple Vision framework
resource: agentmemory://observation/obs_mx9evsyg_aa332f746a1b
tags: ["OCR", "Apple Vision framework", "Swift", "VNRecognizeTextRequest", "commandrun"]
timestamp: 2026-12-04T20:03:41.272676+00:00
source: agentmemory
session_id: 20261204_140307_28f374
importance: 3
confidence: 1
---
# Summary

A Swift script was executed via terminal to perform OCR on a dashboard screenshot. The script successfully extracted text elements and their bounding box midpoints, revealing technical specifications and part identifiers.

## Facts
- Image dimensions: 1398.0 x 605.0
- Extracted text includes product codes (e101, e102, e105, e109, e112, e118, e126, e130, e143) and descriptions (Black on white, Gold on black, Solid inlay, Random inlay, Approximate inlay preview, DXF, OXF)
- The process used VNRecognizeTextRequest with .accurate recognition level

## Concepts
- OCR
- Apple Vision framework
- Swift
- VNRecognizeTextRequest

## Files
- `/Users/davec/.hermes/cache/documents/native-inputs/c313629d9018640047c4ff528ba19e1405f75d61ba15742f391f898eabd4a63e/dashboard_20261204_133558_afccc446_CleanShot_2026-12-04_at_13.35.31_ce633d.png`

_Importance: 3 · Confidence: 1_
