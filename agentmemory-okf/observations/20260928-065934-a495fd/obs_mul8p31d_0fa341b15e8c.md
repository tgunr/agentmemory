---
type: Observation
title: Update skill documentation for providers and DXF processing
description: Patching provider-catalogs and dxf-vector-files skills
resource: agentmemory://observation/obs_mul8p31d_0fa341b15e8c
tags: ["router models", "variable pass-through pricing", "DXF feature digestion", "ezdxf explode", "LLM classification", "observation"]
timestamp: 2026-09-28T12:44:37.150359+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 6
confidence: 1
---
# Summary

The agent updated several skills to include critical operational knowledge. This includes how to handle router-based models, pricing reporting, and technical best practices for processing DXF vector files with LLMs to avoid context overflow.

## Facts
- Added details about third-party routers in the provider catalog (e.g., TypeSafe, OpenRouter).
- Documented that routers have variable pricing (pricing.prompt/completion == "-1") and require reporting the actual routed model and cost.
- Added a pitfall warning: never deny a model's existence without checking the provider's catalog first.
- Added instructions for classifying DXF files: reduce to numeric feature digest using ezdxf instead of sending raw text.
- Specified requirement to flatten blocks using `insert.explode()` before feature computation.
- Created new reference file `references/llm-classification.md`.

## Concepts
- router models
- variable pass-through pricing
- DXF feature digestion
- ezdxf explode
- LLM classification

## Files
- `references/llm-classification.md`

_Importance: 6 · Confidence: 1_
