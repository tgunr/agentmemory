---
type: CommandRun
title: qlmanage preview capability test for txt, png, and dxf files
description: Terminal command tested Quick Look preview generation on multiple file types in /tmp/qt
resource: agentmemory://observation/obs_mw6mmqce_aeb0a297d1bb
tags: ["Quick Look", "qlmanage", "file preview generation", "macOS", "commandrun"]
timestamp: 2026-11-07T16:37:34.042853+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to test macOS Quick Look (qlmanage) preview generation across different file types. Text and PNG files produced previews successfully, while both DXF test files failed to generate any preview. This indicates DXF is not supported by Quick Look on this system.

## Facts
- Created /tmp/qt directory with t.txt (hello world) and Black.png copied from system desktop pictures
- qlmanage successfully produced a preview for qt/t.txt with URL type public.plain-text
- qlmanage successfully produced a preview for qt/Black.png with URL type public.png
- qlmanage did not produce any preview for two DXF files: 2-line.dxf and test.dxf
- Command exit code was 0 with no error

## Concepts
- Quick Look
- qlmanage
- file preview generation
- macOS

## Files
- `/tmp/qt/t.txt`
- `/tmp/qt/Black.png`
- `/Users/davec/Desktop/DXF/image-classifier/.vercel/output/static/samples/2-line.dxf`
- `/Users/davec/Desktop/PrusaSlicer/deps/build/dep_CGAL-prefix/src/dep_CGAL/Boolean_set_operations_2/examples/Boolean_set_operations_2/test.dxf`

_Importance: 5 · Confidence: 1_
