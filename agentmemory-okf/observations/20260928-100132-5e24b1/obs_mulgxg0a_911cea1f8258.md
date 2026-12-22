---
type: FileRead
title: Skill viewed: cad-pattern-classifier
description: skill_view retrieved SKILL.md for DXF batch classification skill
resource: agentmemory://observation/obs_mulgxg0a_911cea1f8258
tags: ["DXF batch classification", "ezdxf geometry digest", "dxf-colorize preview rendering", "classificacin de dibujos DXF", "fileread"]
timestamp: 2026-09-28T16:35:04.136786+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

Viewed the cad-pattern-classifier skill definition, which provides a batch DXF drawing classification pipeline. It digests geometry features with ezdxf, classifies drawings into user-defined or fallback categories, and optionally generates colorized previews via dxf-colorize. The skill emphasizes non-destructive output, confidence-scored proposals, and integration with Hermes chat completion for improved accuracy.

## Facts
- Skill name: cad-pattern-classifier, version 1.0.0, author davec, license MIT
- Description: Classify DXF drawings in batch. Digests and previews.
- Tags: cad, dxf, classification, vector, patterns, batch
- Related skills: dxf-vector-files, dxf-colorize, openscad-cad
- Path: software-development/cad-pattern-classifier/SKILL.md
- Skill directory: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier
- Workflow: discover DXF files, digest with ezdxf (entity counts, extents, areas, layers, blocks), classify via rule-based stub or chat completion, optionally render previews with dxf-colorize, summarize results
- Outputs per file: <base>_digest.json, <base>_verdict.json (pattern, confidence, process, evidence[], next_step), optional colorized preview
- Script: scripts/batch_classify.py supports single file, globs, --outdir, --preview, --taxonomy options
- Invariants: never overwrite source files; classification is a proposal not a verdict; prefer user-provided labels over hardcoded taxonomies
- Linked references: references/taxonomy.md

## Concepts
- DXF batch classification
- ezdxf geometry digest
- dxf-colorize preview rendering
- classificacin de dibujos DXF

## Files
- `software-development/cad-pattern-classifier/SKILL.md`
- `scripts/batch_classify.py`
- `references/taxonomy.md`

_Importance: 5 · Confidence: 1_
