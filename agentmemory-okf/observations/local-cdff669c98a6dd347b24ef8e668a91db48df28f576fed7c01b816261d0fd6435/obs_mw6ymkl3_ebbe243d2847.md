---
type: file_write
title: Pure-python DXF census utility written
description: Script at /tmp/dxfcensus.py parses DXF entity counts without ezdxf
resource: agentmemory://observation/obs_mw6ymkl3_ebbe243d2847
tags: ["DXF parsing", "pure Python", "CAD entity census", "group code value pairs", "file_write"]
timestamp: 2026-11-07T22:13:21.971303+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

A utility script was created to census DXF files without the ezdxf dependency. It decodes files as latin-1, walks group-code/value pairs, identifies the ENTITIES section, and tallies entity types, with CLI output of total count and top 25 types.

## Facts
- File written to /tmp/dxfcensus.py (resolved /private/tmp/dxfcensus.py), 1757 bytes
- Pure-Python DXF reader decoding latin-1, parsing code/value pairs
- Counts entity types within ENTITIES section; tracks extents/colors/layers variables
- CLI accepts multiple file paths via sys.argv and prints top 25 entity types
- Lint status ok and file verified

## Concepts
- DXF parsing
- pure Python
- CAD entity census
- group code value pairs

## Files
- `/tmp/dxfcensus.py`

_Importance: 4 · Confidence: 1_
