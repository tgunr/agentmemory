---
type: Search
title: Search for model_registry and model_source across hermes-agent
description: Searched /Users/davec/.hermes/hermes-agent for pattern "model_registry|model_source"
resource: agentmemory://observation/obs_mt9wvwmi_6ad3b26a4636
tags: ["model_registry pattern", "segment_anything sam_model_registry", "MLops skills", "torchtitan config registry", "search"]
timestamp: 2026-08-26T09:48:49.767760+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

A file search for "model_registry|model_source" returned 36 matches concentrated in MLops documentation and segment-anything model references. The results reveal two distinct registry patterns: segment_anything's sam_model_registry for loading vision model checkpoints, and torchtitan's model_registry() for LLaMA3 configuration. This surfaces existing model registration conventions used across the hermes-agent codebase.

## Facts
- 36 total matches found across documentation and reference files
- Primary matches involve segment_anything's sam_model_registry loading SAM models (vit_h, vit_b, vit_l) with checkpoint files like sam_vit_h_4b8939.pth, sam_vit_b_01ec64.pth, sam_vit_l_0b3195.pth, medsam_vit_b.pth
- Secondary matches involve torchtitan's model_registry() call inside LLaMA3 config registry for parameter specification
- Key files include optional-skills/mlops/models/segment-anything-model/SKILL.md, references/advanced-usage.md, references/troubleshooting.md, optional-skills/mlops/torchtitan/SKILL.md, and website docs under mlops

## Concepts
- model_registry pattern
- segment_anything sam_model_registry
- MLops skills
- torchtitan config registry

## Files
- `/Users/davec/.hermes/hermes-agent/optional-skills/mlops/models/segment-anything-model/SKILL.md`
- `/Users/davec/.hermes/hermes-agent/optional-skills/mlops/models/segment-anything-model/references/advanced-usage.md`
- `/Users/davec/.hermes/hermes-agent/optional-skills/mlops/models/segment-anything-model/references/troubleshooting.md`
- `/Users/davec/.hermes/hermes-agent/optional-skills/mlops/torchtitan/SKILL.md`
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/skills/optional/mlops/mlops-torchtitan.md`
- `/Users/davec/.hermes/hermes-agent/website/docs/user-guide/skills/optional/mlops/mlops-models-segment-anything-model.md`

_Importance: 3 · Confidence: 1_
