---
type: CommandRun
title: Test ezdxf path command extraction
description: Running inline Python script to inspect DXF paths
resource: agentmemory://observation/obs_mxnrdb3w_5b812fc3d5fb
tags: ["ezdxf", "DXF path commands", "Python property vs method", "commandrun"]
timestamp: 2026-12-14T21:01:59.804756+00:00
source: agentmemory
session_id: local-17bdf9571951568db63bc2a595911ec14ce14bf6457790099b6f0cc3c47d1620
importance: 4
confidence: 1
---
# Summary

An attempt was made to debug ezdxf path commands and curve detection using an inline Python script. The script failed because it treated the 'has_curves' attribute as a method instead of a property.

## Facts
- Script uses ezdxf to read 'Samples/111.dxf'
- Attempted to call p.has_curves() which resulted in a TypeError
- Error: TypeError: 'bool' object is not callable (suggests has_curves is a property, not a method)
- Command list includes LINE_TO, CURVE3_TO, CURVE4_TO, and MOVE_TO

## Concepts
- ezdxf
- DXF path commands
- Python property vs method

## Files
- `~/Desktop/DXF/Samples/111.dxf`

_Importance: 4 · Confidence: 1_
