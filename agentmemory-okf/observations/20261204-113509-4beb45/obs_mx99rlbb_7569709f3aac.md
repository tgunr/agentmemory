---
type: Search
title: Searched vision-related tool files for AUXILIARY_VISION_MODEL and vision_analyze
description: search_files across /Users/davec/.hermes/hermes-agent/tools matching *vision*
resource: agentmemory://observation/obs_mx99rlbb_7569709f3aac
tags: ["vision_analyze tool", "AUXILIARY_VISION_MODEL", "native fast path", "image gate", "search"]
timestamp: 2026-12-04T17:40:26.663261+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

A search_files call located 26 matches for AUXILIARY_VISION_MODEL|vision_analyze across three vision tool modules. The primary implementation lives in vision_tools.py, defining the vision_analyze tool, its native fast path, and the shared image gate. Supporting files handle history budgeting and image preparation fallbacks.

## Facts
- Tool: search_files, pattern: AUXILIARY_VISION_MODEL|vision_analyze, glob: *vision*, path: /Users/davec/.hermes/hermes-agent/tools
- Total matches: 26 across 3 files
- vision_tools.py contains core definitions: vision_analyze_tool at line 893, _handle_vision_analyze at line 1018, _vision_analyze_native at line 700, name="vision_analyze" at line 1036
- vision_tools_history_budget.py references vision_analyze at lines 3 and 107 (history embed sizing)
- vision_tools_image_prep.py references vision_analyze at lines 158, 202, 231, 237 (rasterizer dependencies and fallback guidance)
- The gate for vision tools is at vision_tools.py line 575 covering vision_analyze, browser, and computer_use capture routes
- Auxiliary model config uses AUXILIARY_VISION_MODEL env var for vision lane (line 1031)

## Concepts
- vision_analyze tool
- AUXILIARY_VISION_MODEL
- native fast path
- image gate

## Files
- `/Users/davec/.hermes/hermes-agent/tools/vision_tools.py`
- `/Users/davec/.hermes/hermes-agent/tools/vision_tools_history_budget.py`
- `/Users/davec/.hermes/hermes-agent/tools/vision_tools_image_prep.py`

_Importance: 5 · Confidence: 1_
