---
type: FileRead
title: Loaded cad-pattern-classifier SKILL.md for DXF batch classification
description: Skill documentation for classifying DXF drawings with ezdxf digests and optional colorized previews
resource: agentmemory://observation/obs_muln0oe0_c165cbd58ca0
tags: ["DXF classification", "ezdxf", "batch processing", "INSERT explode", "dxf-colorize", "geometry feature digest", "taxonomy override", "fileread"]
timestamp: 2026-09-28T19:25:32.661621+00:00
source: agentmemory
session_id: 20260928_142501_d2d441
importance: 3
confidence: 1
---
# Summary

The agent loaded the cad-pattern-classifier skill documentation to learn how to batch-classify DXF drawings. The skill defines a pipeline of ezdxf-based feature digesting, rule/classification with optional LLM replacement, and optional dxf-colorize previews, with strict rules never to overwrite sources and to report confidence and geometry evidence. This matters because it establishes reusable workflow and output conventions for many-file CAD analysis tasks.

## Facts
- Skill cad-pattern-classifier v1.0.0 by davec, MIT license, tags include cad/dxf/classification/vector/patterns/batch; related skills are dxf-vector-files, dxf-colorize, openscad-cad.
- Purpose: batch-classify DXF drawings by type (artwork/ornament, mechanical profile, toolpath, sheet drawing) and output a digest plus suggested category per file with optional colorized previews.
- Invariants: never overwrite the source file (outputs go adjacent to source or to --outdir); classification is a proposal, not a verdict, and must report confidence plus evidence tied to actual geometry fields; prefer user-supplied labels (directory names, project prefixes) over hardcoded taxonomies.
- Per-file outputs are a digest JSON and a verdict JSON containing pattern, confidence, process, evidence[], and next_step; optional colorized variants when --preview is used.
- Digesting uses ezdxf locally: entity type counts, closed/open ratios, extents, areas, layer names, text/dim counts, block/insert counts, repeated radii; INSERT blocks must be flattened with insert.explode() before counting while keeping pre-explode and post-explode counts.
- Classification starts as a rule-based stub for standalone use and should be replaced with a chat completion in Hermes; to cut batch cost, reduce evidence fields sent to the model or route easy cases to a small model.
- CLI: python3 scripts/batch_classify.py <file-or-glob> [--outdir DIR] [--preview] [--taxonomy "ornament,mechanical,toolpath,sheet"]; --preview requires dxf-colorize on PATH; exits 0 with a summary printed to stdout.

## Concepts
- DXF classification
- ezdxf
- batch processing
- INSERT explode
- dxf-colorize
- geometry feature digest
- taxonomy override

## Files
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`

_Importance: 3 · Confidence: 1_
