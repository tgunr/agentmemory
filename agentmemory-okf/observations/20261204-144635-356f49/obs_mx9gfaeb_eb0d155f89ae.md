---
type: discovery
title: cad-pattern-classifier skill metadata viewed
description: skill_view returned skill definition for batch DXF drawing classification
resource: agentmemory://observation/obs_mx9gfaeb_eb0d155f89ae
tags: ["DXF classification", "ezdxf", "batch processing", "Hermes skill", "discovery"]
timestamp: 2026-12-04T20:46:49.955025+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full definition of the cad-pattern-classifier skill, which batch-classifies DXF drawings by digesting geometry locally with ezdxf and proposing categories with confidence scores. It emits digest and verdict JSON files adjacent to sources (or in --outdir), optionally renders colorized previews, and never overwrites input files, making it safe for unattended batch runs.

## Facts
- Skill name: cad-pattern-classifier, version 1.0.0, author: davec, license: MIT
- Tags: cad, dxf, classification, vector, patterns, batch
- Related skills: dxf-vector-files, dxf-colorize, openscad-cad
- Path: software-development/cad-pattern-classifier/SKILL.md
- Skill dir: /Users/davec/.hermes/skills/software-development/cad-pattern-classifier
- Digests DXF geometry with ezdxf: entity counts, closed/open ratios, extents, areas, layer names, text/dim counts, block/insert counts, repeated radii; flattens INSERT blocks via insert.explode()
- Outputs per file: <base>_digest.json and <base>_verdict.json (pattern, confidence, process, evidence[], next_step); optional colorized previews via dxf-colorize
- Invariants: never overwrite source files; classification is a proposal with confidence and evidence tied to geometry fields; prefer user's existing labels
- Script: scripts/batch_classify.py supports single file, globs, --outdir, --preview, --taxonomy

## Concepts
- DXF classification
- ezdxf
- batch processing
- Hermes skill

## Files
- `software-development/cad-pattern-classifier/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier`

_Importance: 4 · Confidence: 1_
