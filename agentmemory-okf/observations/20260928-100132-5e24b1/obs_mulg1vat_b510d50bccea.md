---
type: discovery
title: dxf-vector-files skill: LLM-based DXF drawing classification
description: Viewed references/llm-classification.md skill document
resource: agentmemory://observation/obs_mulg1vat_b510d50bccea
tags: ["DXF classification", "ezdxf feature digest", "LLM structured JSON output", "router model pass-through billing", "evidence-based verdicts", "discovery"]
timestamp: 2026-09-28T16:10:30.963393+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

Viewed the dxf-vector-files skill document describing an LLM-based DXF classification system. It extracts ~25 geometric features locally with ezdxf (blocks exploded first), then sends only the digest to a model in a strict JSON contract with temperature 0, requiring evidence keyed to specific digest fields so bad verdicts remain auditable. Labels should be derived from the user's directory tree or corpus clustering rather than hardcoded, and router usage reports the actual downstream model, cost, and reasoning tokens per call.

## Facts
- Skill: dxf-vector-files in references/llm-classification.md
- Two-stage pipeline: local ezdxf digest (~25 numeric/categorical features) → one temperature-0 LLM call returning strict JSON; model never sees raw DXF
- Discriminative features: entity_types, closed/open path ratios, repeated_circle_radii, hatch_count, dimension/text counts, linetypes_used, extent_mm, aspect_ratio, area min/median/max, layers/layer_names, block_definitions/insert_count, dxf_version, units ($INSUNITS)
- Blocks must be flattened first via insert.explode(); delta between pre- and post-explode entity counters is itself evidence
- Stage 2 outputs: pattern, confidence, manufacturing_process, evidence[] (each tied to a digest field), suggested_next_step; parse defensively via first { and last }
- Router models (e.g., typesafe/jev-router, kilo-auto/efficient) bill pass-through; report routed model, provider, cost, and reasoning_tokens per file
- Label taxonomy precedence: user directory tree → corpus cluster naming → user-dictated labels; hardcoded labels are a hypothesis, not a finding

## Concepts
- DXF classification
- ezdxf feature digest
- LLM structured JSON output
- router model pass-through billing
- evidence-based verdicts

## Files
- `references/llm-classification.md`

_Importance: 5 · Confidence: 1_
