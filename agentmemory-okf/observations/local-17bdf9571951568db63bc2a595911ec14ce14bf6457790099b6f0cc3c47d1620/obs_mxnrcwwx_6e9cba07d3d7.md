---
type: Error
title: Python script crash: dxf_complexity.py
description: TypeError during DXF entity path analysis
resource: agentmemory://observation/obs_mxnrcwwx_6e9cba07d3d7
tags: ["Python TypeError", "DXF parsing", "iterating over methods", "error"]
timestamp: 2026-12-14T21:01:41.409689+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 5
confidence: 1
---
# Summary

Running the DXF complexity analysis script on a sample file failed due to a TypeError. The script attempted to iterate over 'p.command_codes', which is a method rather than an iterable attribute/property.

## Facts
- Command failed with exit code 1
- Error: TypeError: 'method' object is not iterable
- Location: dxf_complexity.py line 253 in _path_from_entity
- Faulty code: sum(1 for c in p.command_codes if c in (3, 4))

## Concepts
- Python TypeError
- DXF parsing
- iterating over methods

## Files
- `~/.hermes/kanban/workspaces/t_f54812bc/dxf_complexity.py`
- `~/Desktop/DXF/Samples/111.dxf`

_Importance: 5 · Confidence: 1_
