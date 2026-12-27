---
type: Error
title: Conversion probe fails importing cairosvg due missing libcairo
description: Environment dependency check for DXF conversion tooling
resource: agentmemory://observation/obs_mupvazxj_5d5bb66d5773
tags: ["ezdxf", "cairosvg", "libcairo dependency", "DXF conversion", "error"]
timestamp: 2026-10-01T18:28:35.814474+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

The probe successfully verified ezdxf, matplotlib, and PyMuPDF-related backends, but failed at cairosvg import because libcairo is unavailable. This blocks any SVG conversion path depending on cairosvg until the Cairo native library is installed.

## Facts
- ezdxf 1.4.4 is installed with RenderContext and Frontend available
- MatplotlibBackend and PyMuPdfBackend are available
- PyMuPDF is required for PDF-related functionality and carries an AGPL license
- matplotlib 3.11.2 is installed
- cairosvg import fails because no cairo shared library is installed
- Probe script path is /tmp/probe_conv.py

## Concepts
- ezdxf
- cairosvg
- libcairo dependency
- DXF conversion

## Files
- `/tmp/probe_conv.py`

_Importance: 5 · Confidence: 1_
