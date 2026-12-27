---
type: CommandRun
title: DXF true_color roundtrip persistence test with ezdxf
description: Testing SPLINE true_color preservation across save/reload
resource: agentmemory://observation/obs_mumm7ebw_016da8c46604
tags: ["ezdxf", "DXF true_color", "SPLINE entity", "DXF roundtrip persistence", "commandrun"]
timestamp: 2026-09-29T11:50:32.778214+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

An ezdxf script inspected two DXF files and tested whether SPLINE true_color survives a save/reload cycle. Setting the color and saving as AC1015 produced a file where the SPLINE's true_color read back as None. Changing dxfversion programmatically is supported but does not restore color persistence.

## Facts
- monsterypodkladki.dxf: dxfversion AC1015 R2000
- Document.dxf: dxfversion AC1032 R2018
- Setting SPLINE.dxf.true_color = 0x00E6D2 then saving and reloading yields true_color: None
- Programmatic dxfversion change to AC1015 succeeds but true_color still None after roundtrip

## Concepts
- ezdxf
- DXF true_color
- SPLINE entity
- DXF roundtrip persistence

## Files
- `/Volumes/davec/3cl/design/monsterypodkladki.dxf`
- `/Users/davec/Desktop/DXF/Document.dxf`
- `/tmp/dxf-colorize-test/probe.dxf`
- `/tmp/dxf-colorize-test/probe2.dxf`

_Importance: 5 · Confidence: 1_
