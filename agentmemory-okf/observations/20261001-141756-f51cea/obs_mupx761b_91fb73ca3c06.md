---
type: Error
title: cp failed with "Resource deadlock avoided" on macOS
description: Copying DXF sample files to tests/fixtures failed
resource: agentmemory://observation/obs_mupx761b_91fb73ca3c06
tags: ["macOS filesystem error", "fcopyfile deadlock", "error"]
timestamp: 2026-10-01T19:21:36.330343+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 4
confidence: 1
---
# Summary

The mkdir and cp of two DXF sample files failed on macOS with a "Resource deadlock avoided" fcopyfile error, preventing the subsequent pytest run from executing. This is a macOS filesystem-level issue, possibly related to file attributes or resource forks.

## Facts
- Command attempted to create tests/fixtures/ and copy 13.dxf and 2-line.dxf from image-classifier/public/samples/
- cp failed with "fcopyfile failed: Resource deadlock avoided" for both files
- Exit code 1; pytest was not reached
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- macOS filesystem error
- fcopyfile deadlock

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/fixtures/13.dxf`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests/fixtures/2-line.dxf`

_Importance: 4 · Confidence: 1_
