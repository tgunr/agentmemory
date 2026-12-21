---
type: CommandRun
title: Probe SVG conversion tool availability
description: Terminal check for inkscape, rsvg-convert, cairosvg, convert, python3
resource: agentmemory://observation/obs_mwngk0a5_0591c57fa546
tags: ["SVG conversion", "ImageMagick", "Python virtual environment", "dependency check", "commandrun"]
timestamp: 2026-11-19T11:19:34.250524+00:00
source: agentmemory
session_id: local-68d89dedaa73e303a49f364cef802baa766a2c98d7e9add9c2076b7d28f27555
importance: 3
confidence: 1
---
# Summary

The terminal probed for SVG rasterization dependencies and found only ImageMagick's convert and a Hermes-managed Python3. Neither cairosvg CLI nor Python module is available, nor are inkscape or rsvg-convert, leaving ImageMagick as the only present conversion tool.

## Facts
- inkscape: not found
- rsvg-convert: not found
- cairosvg: not found as command or Python module
- convert (ImageMagick): /opt/homebrew/bin/convert
- python3: /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/0eaf0efc64434d3c870bec592220490c/venv/bin/python3
- Python cairosvg import failed with ModuleNotFoundError

## Concepts
- SVG conversion
- ImageMagick
- Python virtual environment
- dependency check

## Files
- `/opt/homebrew/bin/convert`
- `/Users/davec/.hermes/installs/977a2b64e85cdb79/environments/0eaf0efc64434d3c870bec592220490c/venv/bin/python3`

_Importance: 3 · Confidence: 1_
