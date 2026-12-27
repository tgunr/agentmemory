---
type: Error
title: DXF rasterization fails with resource deadlock error
description: Python script testing imgtagplus rasterize_vector on sample DXF files
resource: agentmemory://observation/obs_mupx0hwp_0158d3c04b2d
tags: ["DXF rasterization", "file I/O error", "imgtagplus converter", "资源死锁 / resource deadlock", "error"]
timestamp: 2026-10-01T19:16:25.126060+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

An attempt to rasterize sample DXF files using the imgtagplus-fork converter crashed immediately with an OSError "Resource deadlock avoided" while reading the file header. The error originates in imgtagplus/converter.py and prevents any image output, suggesting a file-access or environment issue that needs investigation before vector-to-raster conversion can proceed.

## Facts
- Command ran from /Users/davec/Desktop/DXF/imgtagplus-fork using .venv/bin/python
- Script attempted to rasterize 13.dxf and 2-line.dxf via imgtagplus.converter.rasterize_vector
- Failed on first file with OSError [Errno 11] Resource deadlock avoided in _read_head at converter.py line 107
- Error wrapped as VectorFormatError in detect_vector_format (converter.py line 96) called from rasterize_vector (line 158)
- Exit code was 1; no output produced for either file
- A grep for ezdxf|matplotlib in requirements-full.txt and pyproject.toml was also part of the command

## Concepts
- DXF rasterization
- file I/O error
- imgtagplus converter
- 资源死锁 / resource deadlock

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/converter.py`
- `/Users/davec/Desktop/DXF/image-classifier/public/samples/13.dxf`
- `/Users/davec/Desktop/DXF/image-classifier/public/samples/2-line.dxf`
- `requirements-full.txt`
- `pyproject.toml`

_Importance: 5 · Confidence: 1_
