---
type: CommandRun
title: Inspected ASCII DXF header of in_lf.dxf
description: First 400 bytes of /tmp/dwgtest/in_lf.dxf dumped with od -c
resource: agentmemory://observation/obs_mw9gcrlr_385a0997fd65
tags: ["DXF", "ASCII DXF", "AutoCAD drawing format", "DXF header variables", "line endings", "od byte dump", "commandrun"]
timestamp: 2026-11-09T16:05:09.946378+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 2
confidence: 1
---
# Summary

A terminal command inspected the first 400 bytes of /tmp/dwgtest/in_lf.dxf to check its DXF header. The dump shows an ASCII DXF with HEADER variables including AC1032 and ISO8859-1, and the filename suggests an LF line-ending fixture.

## Facts
- Command ran in /tmp/dwgtest and piped the first 400 bytes of in_lf.dxf through head -c 400 and od -c.
- Command exited with code 0 and no error output.
- The inspected prefix is ASCII DXF text and begins with a SECTION / HEADER group.
- Header variables visible include $ACADVER = AC1032, $ACADMAINTVER = 90, $DWGCODEPAGE = ISO8859-1, $LASTSAVEDBY = davec, and $REQUIREDVERSIONS = 160.
- $INSBASE is shown as 100.0, 200.0, 300.0, and $EXTMIN / $EXTMAX entries appear in the prefix.
- The filename in_lf.dxf suggests an LF line-ending test fixture, but only a 400-byte prefix was examined.

## Concepts
- DXF
- ASCII DXF
- AutoCAD drawing format
- DXF header variables
- line endings
- od byte dump

## Files
- `/tmp/dwgtest/in_lf.dxf`

_Importance: 2 · Confidence: 1_
