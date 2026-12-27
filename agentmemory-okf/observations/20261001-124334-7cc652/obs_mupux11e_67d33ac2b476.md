---
type: CommandRun
title: Python environment dependency probe results
description: imgtagplus-fork virtualenv missing key DXF/SVG dependencies
resource: agentmemory://observation/obs_mupux11e_67d33ac2b476
tags: ["Python virtual environment", "dependency check", "DXF library", "SVG rendering", "imgtagplus", "commandrun"]
timestamp: 2026-10-01T18:17:44.064242+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 5
confidence: 1
---
# Summary

A probe script was run against the imgtagplus-fork virtualenv to verify installed dependencies. Python 3.13.9 is active with PIL, numpy, yaml, and onnxruntime available, but ezdxf, matplotlib, and cairosvg are missing, causing ezdxf drawing addon and cairosvg imports to fail.

## Facts
- Executable: /Users/davec/Desktop/DXF/imgtagplus-fork/.venv/bin/python
- Python version: 3.13.9
- site-packages: /Users/davec/Desktop/DXF/imgtagplus-fork/.venv/lib/python3.13/site-packages
- Missing packages: ezdxf, matplotlib, cairosvg
- Available packages: PIL, numpy, yaml, onnxruntime
- ezdxf drawing addon import failed: ModuleNotFoundError No module named 'ezdxf'
- cairosvg import failed: ModuleNotFoundError No module named 'cairosvg'

## Concepts
- Python virtual environment
- dependency check
- DXF library
- SVG rendering
- imgtagplus

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/.venv/bin/python`
- `/tmp/probe_env.py`

_Importance: 5 · Confidence: 1_
