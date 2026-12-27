---
type: FileRead
title: CAD pattern classifier skill loaded
description: Skill documentation for batch classification of DXF vector drawings with ezdxf digests and optional previews
resource: agentmemory://observation/obs_mun4ogwx_ae25e3af7434
tags: ["DXF classification", "ezdxf feature digesting", "INSERT block explosion", "batch file processing", "preview rendering with dxf-colorize", "custom taxonomy labels", "fileread"]
timestamp: 2026-09-29T20:27:42.365873+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

The agent loaded the cad-pattern-classifier skill to understand how to batch-classify DXF drawings. The skill defines a pipeline of ezdxf-based feature digesting, rule-based or model-based classification, optional dxf-colorize previews, and JSON outputs that preserve provenance and confidence. This matters because it establishes safe output conventions and a repeatable workflow for handling many vector files efficiently.

## Facts
- Skill cad-pattern-classifier version 1.0.0 by davec, MIT licensed, tags include cad, dxf, classification, vector, patterns, batch.
- Classifies many DXF drawings into categories such as artwork/ornament, mechanical profile, toolpath, and sheet drawing, producing a digest plus a suggested category with confidence and evidence.
- Per-file outputs are base_digest.json and base_verdict.json containing pattern, confidence, process, evidence array, and next_step; optional colorized previews when --preview is used.
- Invariants: never overwrite source files, treat classification as a proposal rather than a verdict, and prefer user-supplied labels or directory names over hardcoded taxonomies.
- Digesting uses ezdxf locally for entity type counts, closed/open ratios, extents, areas, layer names, text and dimension counts, block/insert counts, and repeated radii; INSERT blocks are flattened via insert.explode() with pre-explode and post-explode counts kept.
- Entry point scripts/batch_classify.py supports single or multiple files, --outdir for output relocation, --taxonomy for custom comma-separated labels, and --preview requiring dxf-colorize on PATH; it exits 0 and prints a summary to stdout.
- Related skills are dxf-vector-files, dxf-colorize, and openscad-cad; taxonomy details live in references/taxonomy.md.

## Concepts
- DXF classification
- ezdxf feature digesting
- INSERT block explosion
- batch file processing
- preview rendering with dxf-colorize
- custom taxonomy labels

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/references/taxonomy.md`

_Importance: 3 · Confidence: 1_
