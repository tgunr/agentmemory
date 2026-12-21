---
type: CommandRun
title: Updated model-selection-routing skill with pricing and validation guidance
description: skill_manage applied two patches to the model-selection-routing skill
resource: agentmemory://observation/obs_mxms6u79_9fc30f1a6feb
tags: ["model-selection-routing", "skill patch / skill_manage", "LLM model pricing authority", "~/.hermes/models_dev_cache.json", "Hermes skill standards", "commandrun"]
timestamp: 2026-12-14T04:37:11.397200+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 5
confidence: 1
---
# Summary

A skill_manage call patched the model-selection-routing skill twice, expanding guidance on validating model availability before recommendation, authoritative pricing sources, reseller-vs-vendor price comparison, and data-handling flags. A second patch cautioned against grep on the large models_dev_cache.json and against pick_model() short-circuiting the model list. One non-blocking lint warning suggests replacing grep references with search_files.

## Facts
- Tool skill_manage executed 2 patch operations on skill "model-selection-routing"; both succeeded
- First patch added model availability validation via minimal base_url call, pricing authority order (provider /v1/models pricing, ~/.hermes/models_dev_cache.json, vendor pricing page), reseller vs vendor comparison, and mayTrainOnYourPrompts/isFree flags
- Second patch warned against grep on ~/.hermes/models_dev_cache.json (multi-megabyte single-line JSON) and against pick_model() returning models[0]
- Lint warning: shell-utility-reference advises naming search_files instead of grep in prose
- Task ID: 5243685a-63c4-4b21-a6d8-153d6123234b; duration 318 ms; no error

## Concepts
- model-selection-routing
- skill patch / skill_manage
- LLM model pricing authority
- ~/.hermes/models_dev_cache.json
- Hermes skill standards

## Files
- `~/.hermes/models_dev_cache.json`

_Importance: 5 · Confidence: 1_
