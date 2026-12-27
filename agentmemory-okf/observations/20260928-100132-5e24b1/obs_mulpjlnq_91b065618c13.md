---
type: FileRead
title: DXF LLM classification reference: digest then strict JSON
description: dxf-vector-files skill reference on two-stage DXF classification
resource: agentmemory://observation/obs_mulpjlnq_91b065618c13
tags: ["DXF classification", "ezdxf feature digest", "LLM JSON-only contract", "block flattening", "router cost reporting", "fileread"]
timestamp: 2026-09-28T20:36:14.815352+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

Read the dxf-vector-files skill reference describing a two-stage pipeline for classifying DXF drawings: a local ezdxf feature digest followed by a single LLM call returning strict JSON. It details which geometric features discriminate classes, defensive JSON parsing, router cost reporting, and how to derive label taxonomies from the user's own data rather than hardcoding them.

## Facts
- Stage 1: local ezdxf digest producing ~25 numeric/categorical features; flatten INSERT blocks via insert.explode() and keep both pre/post-explode counters
- Discriminating fields include entity_types, closed/open path counts and ratio, repeated circle radii, hatch_count, dimension/text counts, linetypes, extent and aspect ratio, area stats, layers, block/insert counts, dxf_version, units
- Stage 2: one model call with system prompt (role + JSON-only contract + label list) at temperature 0, user sends json.dumps(digest) only
- Required outputs: pattern, confidence, manufacturing_process, evidence[] keyed to digest fields, suggested_next_step; parse defensively by first { and last }
- Router calls report r["model"], r["provider"], r["usage"]["cost"], reasoning_tokens; batch cost is sum of heterogeneous per-call prices
- Label sources in preference order: user directory tree, corpus clustering then model naming, user-dictated labels; hardcoded taxonomy is a hypothesis

## Concepts
- DXF classification
- ezdxf feature digest
- LLM JSON-only contract
- block flattening
- router cost reporting

## Files
- `references/llm-classification.md`

_Importance: 5 · Confidence: 1_
