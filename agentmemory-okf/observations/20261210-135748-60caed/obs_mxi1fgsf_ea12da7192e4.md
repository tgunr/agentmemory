---
type: CommandRun
title: Python module availability check shows missing image/vector libraries
description: Terminal command testing scipy, cv2, skimage, svgwrite, ezdxf, cairosvg, numpy, PIL
resource: agentmemory://observation/obs_mxi1fgsf_ea12da7192e4
tags: ["Python dependency check", "image processing libraries", "missing modules", "commandrun"]
timestamp: 2026-12-10T20:56:59.583878+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

A terminal command checked which Python imaging, computer vision, and vector graphics libraries are available. Only numpy 2.5.4 and Pillow 13.0.0 are installed; scipy, OpenCV, scikit-image, svgwrite, ezdxf, and cairosvg are missing, indicating the environment lacks computer vision and SVG/DXF processing capabilities.

## Facts
- scipy: not installed
- cv2 (OpenCV): not installed
- skimage (scikit-image): not installed
- svgwrite: not installed
- ezdxf: not installed
- cairosvg: not installed
- numpy: OK version 2.5.4
- PIL (Pillow): OK version 13.0.0
- Exit code 0; command auto-approved via saved 'always' approval

## Concepts
- Python dependency check
- image processing libraries
- missing modules

_Importance: 5 · Confidence: 1_
