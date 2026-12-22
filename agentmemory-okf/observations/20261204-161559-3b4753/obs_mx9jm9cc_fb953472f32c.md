---
type: discovery
title: Viewed cad-pattern-classifier skill document
description: skill_view returned metadata and full SKILL.md content for DXF batch classification
resource: agentmemory://observation/obs_mx9jm9cc_fb953472f32c
tags: ["DXF batch classification", "ezdxf geometry digest", "CAD pattern classifier", "discovery"]
timestamp: 2026-12-04T22:16:14.028641+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 5
confidence: 1
---
# Summary

The agent retrieved the cad-pattern-classifier skill via skill_view, revealing a batch DXF drawing classification system. The skill digests vector geometry with ezdxf, classifies drawings into user-defined or fallback categories, and emits digest/verdict JSON sidecars plus optional colorized previews, while never mutating source files.

## Facts
- Skill name: cad-pattern-classifier, version 1.0.0, author davec, license MIT
- Description: Classify DXF drawings in batch. Digests and previews.
- Tags: cad, dxf, classification, vector, patterns, batch
- Related skills: dxf-vector-files, dxf-colorize, openscad-cad
- Path: software-development/cad-pattern-classifier/SKILL.md
- Skill dir: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier
- Uses ezdxf to digest entity counts, closed/open ratios, extents, areas, layers, text/dim counts, blocks/inserts
- Outputs per file: _digest.json and _verdict.json; optional colorized previews via dxf-colorize
- Invariant: never overwrite source file; classification is a proposal with confidence and evidence
- Script: scripts/batch_classify.py supports single file, globs, --outdir, --preview, --taxonomy

## Concepts
- DXF batch classification
- ezdxf geometry digest
- CAD pattern classifier

## Files
- `software-development/cad-pattern-classifier/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier`

_Importance: 5 · Confidence: 1_
