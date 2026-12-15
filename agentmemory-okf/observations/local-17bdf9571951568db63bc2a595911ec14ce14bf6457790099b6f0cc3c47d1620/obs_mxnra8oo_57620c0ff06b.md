---
type: CommandRun
title: DXF Path inspection with ezdxf
description: Debugging ezdxf.path.Path object attributes
resource: agentmemory://observation/obs_mxnra8oo_57620c0ff06b
tags: ["ezdxf", "DXF path manipulation", "Python AttributeError", "commandrun"]
timestamp: 2026-12-14T20:59:36.696405+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 3
confidence: 1
---
# Summary

The user attempted to inspect the properties of a DXF path object using ezdxf to find geometry data. The script failed because 'start_vertex' is not a valid attribute, though 'start' and 'end' appear to be available.

## Facts
- Attempted to access 'start_vertex' and 'end_vertex' on an ezdxf Path object.
- AttributeError: 'Path' object has no attribute 'start_vertex'.
- The Path object contains attributes like 'start', 'end', 'control_vertices', and 'commands'.
- The command was executed in ~/Desktop/DXF using a virtual environment python3.

## Concepts
- ezdxf
- DXF path manipulation
- Python AttributeError

## Files
- `~/Desktop/DXF/Samples/111.dxf`

_Importance: 3 · Confidence: 1_
