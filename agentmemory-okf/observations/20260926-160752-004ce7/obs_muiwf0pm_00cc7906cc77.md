---
type: CommandRun
title: DXF spline color assignment script fails on object id mismatch
description: Python terminal script processing 110 splines with ezdxf
resource: agentmemory://observation/obs_muiwf0pm_00cc7906cc77
tags: ["ezdxf DXF entity processing", "golden angle color generation", "Python object identity (id()) pitfall across document instances", "commandrun"]
timestamp: 2026-09-26T21:25:19.830628+00:00
source: agentmemory
session_id: 20260926_160752_004ce7
importance: 5
confidence: 1
---
# Summary

A Python script attempted to assign per-spline true colors to 110 DXF splines using golden-angle hues, then save a colored DXF plus print-ready PNG and PDF. It succeeded at generating 110 unique colors but crashed during DXF writing because it matched entities across two separate ezdxf.readfile() calls using Python id(), which does not work since each readfile() returns new object instances. No output files were produced.

## Facts
- Script read DXF from /Users/davec/.hermes/images/upload_20260926_161114_1.png and found 110 SPLINE entities
- 110 unique vibrant colors generated using golden-angle hue rotation (GOLD = 137.508 degrees, HSV 0.92/0.95)
- Script crashed with KeyError: 4450208768 at line 38 when trying to assign true_color via id() matching between two separate ezdxf.readfile() document objects
- id() object identity matching fails because ezdxf.readfile() creates new entity instances, so no output DXF/PNG/PDF files were created
- Exit code was 0 despite the Python traceback; /tmp/dxf_vibrant* glob found no files

## Concepts
- ezdxf DXF entity processing
- golden angle color generation
- Python object identity (id()) pitfall across document instances

## Files
- `/Users/davec/.hermes/images/upload_20260926_161114_1.png`
- `/tmp/dxf_vibrant_each.dxf`

_Importance: 5 · Confidence: 1_
