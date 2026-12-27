---
type: FileRead
title: DXF drawing classification skill document
description: references/llm-classification.md viewed via skill_view
resource: agentmemory://observation/obs_mulds9pm_ad58c7d7f1ef
tags: ["DXF feature extraction", "LLM classification pipeline", "ezdxf", "structured JSON extraction", "router model batching", "evidence-based classification", "taxonomy derivation from directory structure", "fileread"]
timestamp: 2026-09-28T15:07:03.846177+00:00
source: agentmemory
session_id: 20260928_100132_5e24b1
importance: 5
confidence: 1
---
# Summary

The skill document describes an LLM-based DXF classification system where geometry is digested locally with ezdxf into ~25 features, then classified by a single strict-JSON model call. It covers feature selection, block flattening, prompt engineering with evidence grounding, defensive parsing, router cost reporting, and taxonomy derivation from directory structure rather than hardcoded labels.

## Facts
- Two-stage pipeline: local ezdxf digest producing ~25 numeric/categorical features, then one LLM call returning strict JSON; the model never sees raw DXF
- Key discriminating digest fields: entity_types, closed/open path counts, repeated circle radii, hatch count, dimension/text count, linetypes, extents, area min/median/max, layers, block definitions, dxf_version, units
- Blocks must be flattened with insert.explode() before digesting; keep pre- and post-explode entity counters since the delta is evidence
- Stage 2 uses system prompt with JSON-only contract, label definitions, temperature 0; user message is json.dumps(digest) only
- Required output keys: pattern, confidence, manufacturing_process, evidence[] tied to digest fields, suggested_next_step
- Defensive JSON parsing: locate first { and last } before json.loads, preserve raw text for non-JSON replies
- Router models are called like chat models; report model, provider, cost, and reasoning_tokens per call to track heterogeneous batch costs
- Label taxonomy derivation order: user's directory tree first, then corpus clustering with model-named clusters, then user-dictated labels

## Concepts
- DXF feature extraction
- LLM classification pipeline
- ezdxf
- structured JSON extraction
- router model batching
- evidence-based classification
- taxonomy derivation from directory structure

## Files
- `references/llm-classification.md`

_Importance: 5 · Confidence: 1_
