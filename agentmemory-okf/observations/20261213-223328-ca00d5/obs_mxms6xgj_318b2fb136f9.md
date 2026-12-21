---
type: decision
title: Patched model-selection-routing skill guidance
description: skill_manage tool updated documentation for ~/.hermes/models_dev_cache.json handling
resource: agentmemory://observation/obs_mxms6xgj_318b2fb136f9
tags: ["model selection routing", "~/.hermes/models_dev_cache.json", "JSON filtering with Python json.load", "avoiding raw text search on large single-line JSON", "decision"]
timestamp: 2026-12-14T04:37:15.619916+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 4
confidence: 1
---
# Summary

The skill_manage tool applied a single patch to the model-selection-routing skill, broadening guidance to avoid any text search tool (not just grep) when accessing ~/.hermes/models_dev_cache.json. The multi-megabyte single-line JSON file can dump millions of characters into context if matched raw; the documented fix is to filter with Python's json.load() and output only the needed cost and limit fields. The patch was applied successfully with no errors.

## Facts
- Tool: skill_manage, action: patch, skill name: model-selection-routing
- Replaced "Never grep ~/.hermes/models_dev_cache.json" with "Never read ~/.hermes/models_dev_cache.json with a text search tool"
- Changed "raw grep dumps millions of characters" to "raw match dumps millions of characters"
- Recommended approach: use python json.load(...) then print only matching provider/model's cost and limit
- Operation succeeded: operations_applied: 1, is_error: false, status: ok

## Concepts
- model selection routing
- ~/.hermes/models_dev_cache.json
- JSON filtering with Python json.load
- avoiding raw text search on large single-line JSON

## Files
- `~/.hermes/models_dev_cache.json`

_Importance: 4 · Confidence: 1_
