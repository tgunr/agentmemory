---
type: discovery
title: Viewed cad-pattern-classifier skill documentation
description: CAD Pattern Classifier skill for batch DXF classification
resource: agentmemory://observation/obs_muloyln9_8282150e17aa
tags: ["DXF classification", "ezdxf digestion", "batch vector processing", "CAD pattern recognition", "discovery"]
timestamp: 2026-09-28T20:19:55.025229+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 4
confidence: 1
---
# Summary

The skill documentation describes a batch DXF classification tool. It digests vector drawings using ezdxf to extract geometric features, classifies them into categories, and optionally renders colorized previews. Outputs are JSON digests and verdicts adjacent to source files.

## Facts
- Skill name: cad-pattern-classifier, version 1.0.0, author davec, MIT license
- Path: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier/SKILL.md
- Purpose: classify DXF drawings in batch, producing digest + suggested category per file with optional colorized previews
- Tags: cad, dxf, classification, vector, patterns, batch
- Related skills: dxf-vector-files, dxf-colorize, openscad-cad
- Linked files: references/taxonomy.md, scripts/batch_classify.py
- Outputs per file: <base>_digest.json (feature digest) and <base>_verdict.json (pattern, confidence, process, evidence, next_step)
- Workflow: discover files, digest with ezdxf (entity counts, extents, areas, layers, text/dim, blocks; explode INSERT blocks), classify, render previews via dxf-colorize, summarize
- Invariants: never overwrite source; classification is proposal not verdict; prefer user labels over hardcoded taxonomy
- Script usage: python3 scripts/batch_classify.py <files> [--outdir DIR] [--preview] [--taxonomy LABELS]

## Concepts
- DXF classification
- ezdxf digestion
- batch vector processing
- CAD pattern recognition

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/SKILL.md`

_Importance: 4 · Confidence: 1_
