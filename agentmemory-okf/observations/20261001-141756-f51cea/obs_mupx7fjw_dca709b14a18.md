---
type: Error
title: Resource deadlock avoided copying DXF sample files
description: Terminal command failed while staging test fixtures
resource: agentmemory://observation/obs_mupx7fjw_dca709b14a18
tags: ["resource deadlock avoided", "file copy error", "test fixture staging", "error"]
timestamp: 2026-10-01T19:21:48.664575+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 4
confidence: 1
---
# Summary

The attempt to stage DXF sample fixtures and run pytest failed because reading 13.dxf triggered a "Resource deadlock avoided" error, likely a file-locking or resource contention issue on macOS. No fixtures were copied and the test suite was not executed.

## Facts
- Command attempted to copy /Users/davec/Desktop/DXF/image-classifier/public/samples/13.dxf and 2-line.dxf into tests/fixtures/
- cat failed with "Resource deadlock avoided" on 13.dxf
- Exit code 1; pytest did not run
- Working directory: /Users/davec/Desktop/DXF/imgtagplus-fork

## Concepts
- resource deadlock avoided
- file copy error
- test fixture staging

## Files
- `tests/fixtures/13.dxf`
- `tests/fixtures/2-line.dxf`

_Importance: 4 · Confidence: 1_
