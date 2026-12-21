---
type: discovery
title: Loaded cad-pattern-classifier skill for DXF batch classification
description: Skill v1.0.0 by davec, MIT license, for classifying DXF drawings and producing digests plus optional colorized previews
resource: agentmemory://observation/obs_mx9hltyv_6b1899d32656
tags: ["DXF classification", "CAD vector patterns", "ezdxf feature extraction", "INSERT block explosion", "batch file processing", "dxf-colorize previews", "discovery"]
timestamp: 2026-12-04T21:19:54.871076+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 3
confidence: 1
---
# Summary

The agent loaded the cad-pattern-classifier skill documentation to guide batch DXF classification. The skill defines a safe workflow of ezdxf-based feature digesting, rule-based or model-assisted classification, and optional previews while preserving source files. This matters because it establishes output naming, confidence reporting, and classification invariants for later CAD tasks.

## Facts
- Skill cad-pattern-classifier v1.0.0 (author davec, MIT) classifies DXF drawings by type: artwork/ornament, mechanical profile, toolpath, sheet drawing, and similar vector patterns.
- Invariants: never overwrite the source file; outputs are new files adjacent to the source or in --outdir; classification is a proposal requiring confidence and evidence tied to actual geometry fields; prefer labels the user already uses (directory names, project prefixes), with hardcoded taxonomies only as fallbacks.
- Workflow: discover files via search_files with a *.dxf glob; digest each file locally with ezdxf using entity type counts, closed/open ratios, extents, areas, layer names, text/dimension counts, block/insert counts, and repeated radii, flattening INSERT blocks with insert.explode() while keeping pre-explode and post-explode counts; classify; optionally render previews with dxf-colorize using --mode palette --hatch; aggregate counts by predicted class and flag low-confidence files for manual review.
- Outputs per input file are base_digest.json (feature digest) and base_verdict.json (pattern, confidence, process, evidence array, next_step), plus optional colorized variants when --preview is used.
- Script python3 scripts/batch_classify.py supports single or multiple DXF paths, --outdir, --preview (requires dxf-colorize on PATH), and --taxonomy with a comma-separated user label list; it exits 0 and prints a summary to stdout.
- Related skills are dxf-vector-files, dxf-colorize, and openscad-cad.

## Concepts
- DXF classification
- CAD vector patterns
- ezdxf feature extraction
- INSERT block explosion
- batch file processing
- dxf-colorize previews

## Files
- `software-development/cad-pattern-classifier/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/scripts/batch_classify.py`
- `/Users/davec/.hermes/skills/software-development/cad-pattern-classifier/references/taxonomy.md`

_Importance: 3 · Confidence: 1_
