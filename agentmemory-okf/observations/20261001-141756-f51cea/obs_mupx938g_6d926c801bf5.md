---
type: file_write
title: Generated DXF fixture creation script
description: Wrote /tmp/hermes-gen-dxf-fixtures.py (resolved: /private/tmp/hermes-gen-dxf-fixtures.py)
resource: agentmemory://observation/obs_mupx938g_6d926c801bf5
tags: ["DXF file generation", "ezdxf library", "test fixtures", "CAD drawing", "file_write"]
timestamp: 2026-10-01T19:23:06.013261+00:00
source: agentmemory
session_id: 20261001_141756_f51cea
importance: 4
confidence: 1
---
# Summary

A Python script was written to generate DXF test fixtures once. It uses ezdxf to create two drawings: a CNC-part-like plate with holes and a slot across multiple layers, and a minimal two-line drawing, saving both to the project's tests/fixtures directory.

## Facts
- Script generates real DXF fixtures for the converter test suite using ezdxf
- Destination directory: /Users/davec/Desktop/DXF/imgtagplus-fork/tests/fixtures
- Creates generated-part.dxf: 100x60 plate with corner holes, slot, and marks on layers OUTLINE/HOLES/SLOT/MARKS
- Creates 2-lines.dxf: simplest drawing with two crossing lines
- Bytes written: 1117; lint status ok; verified true

## Concepts
- DXF file generation
- ezdxf library
- test fixtures
- CAD drawing

## Files
- `/tmp/hermes-gen-dxf-fixtures.py`
- `/private/tmp/hermes-gen-dxf-fixtures.py`

_Importance: 4 · Confidence: 1_
