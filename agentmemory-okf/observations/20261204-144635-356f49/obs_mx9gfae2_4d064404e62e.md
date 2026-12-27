---
type: discovery
title: Viewed dxf-vector-files skill documentation
description: skill_view returned DXF handling guide with ezdxf
resource: agentmemory://observation/obs_mx9gfae2_4d064404e62e
tags: ["DXF file handling", "ezdxf library", "CAD vector colorization", "headless raster preview rendering", "non-destructive file variants", "discovery"]
timestamp: 2026-12-04T20:46:49.946897+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 3
confidence: 1
---
# Summary

The agent invoked skill_view on dxf-vector-files and received documentation for inspecting, recoloring, and transforming DXF vector drawings with ezdxf. The guide covers detecting DXF-as-image uploads, per-entity colorization strategies (by size, position, random palette), headless preview rendering with ezdxf.addons.drawing on the Agg backend, and delivering colorized variants non-destructively.

## Facts
- Skill name: dxf-vector-files, version 1.0.0, author: hermes-curator, license: MIT
- Tags: dxf, ezdxf, cad, vector, colorize, preview
- Related skills: openscad-printable, openscad-cad
- Tool call succeeded: status ok, duration 736ms
- DXF files uploaded as images land in /Users/davec/.hermes/images/ regardless of true type
- Non-destructive output rule: colorized variants are written next to the source, never overwriting the original

## Concepts
- DXF file handling
- ezdxf library
- CAD vector colorization
- headless raster preview rendering
- non-destructive file variants

## Files
- `/Users/davec/.hermes/images/`

_Importance: 3 · Confidence: 1_
