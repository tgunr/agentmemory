---
type: discovery
title: Viewed cad-pattern-classifier skill metadata
description: skill_view returned capability details for DXF batch classification skill
resource: agentmemory://observation/obs_muputwin_7b2869cdad69
tags: ["DXF batch classification", "ezdxf digest", "CAD pattern classifier", "分類 DXF 図面", "discovery"]
timestamp: 2026-10-01T18:15:18.230419+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The agent retrieved the cad-pattern-classifier skill definition via skill_view. It learned the skill classifies DXF drawings in batch using ezdxf digests and rule-based or LLM classification, producing digest and verdict JSON files per input, with optional colorized previews. This establishes the available tooling and conventions for any CAD classification work.

## Facts
- Skill: cad-pattern-classifier v1.0.0, author davec, license MIT
- Path: software-development/cad-pattern-classifier/SKILL.md; skill_dir: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier
- Tags: cad, dxf, classification, vector, patterns, batch
- Related skills: dxf-vector-files, dxf-colorize, openscad-cad
- Core invariant: never overwrite source files; classification is a proposal with confidence/evidence, not a verdict
- Inputs: one or more DXF files; optional --taxonomy labels; optional --preview for colorized variants
- Outputs per file: <base>_digest.json and <base>_verdict.json (pattern, confidence, process, evidence[], next_step)
- Workflow: discover files, digest locally with ezdxf (entity counts, extents, areas, layers, blocks, repeated radii; explode INSERT blocks), classify via rule-based stub or chat completion, render previews with dxf-colorize, summarize by class
- Script: scripts/batch_classify.py supports single file, globs, --outdir, --taxonomy, --preview flags
- Linked files: references/taxonomy.md, scripts/batch_classify.py

## Concepts
- DXF batch classification
- ezdxf digest
- CAD pattern classifier
- 分類 DXF 図面

## Files
- `software-development/cad-pattern-classifier/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier`

_Importance: 3 · Confidence: 1_
