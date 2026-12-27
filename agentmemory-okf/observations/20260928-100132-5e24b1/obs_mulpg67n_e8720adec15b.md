---
type: FileRead
title: Viewed cad-pattern-classifier skill documentation
description: Skill for batch DXF drawing classification with digests and previews
resource: agentmemory://observation/obs_mulpg67n_e8720adec15b
tags: ["DXF classification", "ezdxf digestion", "batch vector pattern classification", "fileread"]
timestamp: 2026-09-28T20:33:34.821755+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 3
confidence: 1
---
# Summary

The cad-pattern-classifier skill was loaded, describing a batch DXF classification workflow that digests geometry with ezdxf and emits per-file digest and verdict JSONs. It emphasizes non-destructive outputs, confidence/evidence reporting, and preference for user-provided labels, with optional colorized previews via dxf-colorize.

## Facts
- Skill located at software-development/cad-pattern-classifier/SKILL.md under /Users/davec/.hermes/skills/
- Tags: cad, dxf, classification, vector, patterns, batch; related skills: dxf-vector-files, dxf-colorize, openscad-cad
- Linked files: references/taxonomy.md and scripts/batch_classify.py
- Invariants: never overwrite source; classification is a proposal not verdict; prefer user's own labels over hardcoded taxonomy
- Outputs per file: <base>_digest.json (feature digest) and <base>_verdict.json (pattern, confidence, process, evidence[], next_step)
- Workflow: discover files, digest with ezdxf (entity counts, extents, areas, layers, text/dims, blocks; explode INSERT blocks), classify, optional dxf-colorize previews, summarize
- batch_classify.py supports single/multiple files, --outdir, --preview, --taxonomy; --preview requires dxf-colorize on PATH

## Concepts
- DXF classification
- ezdxf digestion
- batch vector pattern classification

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/SKILL.md`

_Importance: 3 · Confidence: 1_
