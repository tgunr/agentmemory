---
type: Search
title: Cura SearchAndReplace post-processing script reference found
description: web_search query about Cura post-processing execute() pattern
resource: agentmemory://observation/obs_mupk32t9_a26734aa008f
tags: ["Cura post-processing plugin", "SearchAndReplace script", "gcode manipulation", "Python Script class execute pattern", "Cura post-processing script", "search"]
timestamp: 2026-10-01T13:14:30.497861+00:00
source: agentmemory
session_id: 20260930_101929_95321f
importance: 5
confidence: 1
---
# Summary

A web search was performed to find Cura post-processing script examples, specifically the SearchAndReplace Script class pattern. The result provided the canonical implementation showing how execute(self, data) processes a list of gcode chunks and returns modified data, serving as a reference template for writing custom post-processing scripts.

## Facts
- Search returned SearchAndReplace.py from Ultimaker/Cura main branch at plugins/PostProcessingPlugin/scripts/SearchAndReplace.py
- The class extends Script and implements getSettingDataString() returning JSON settings with version 2
- execute(self, data) receives data as a list of gcode layer strings and returns modified data list
- Settings include search/replace strings, is_regex bool, enable_layer_search with start/end layer, ignore_start/end, and first_instance_only
- execute uses Application.getInstance().getGlobalContainerStack() to access extruder settings like retraction_enable
- When enable_layer_search is True, ignore_start and ignore_end are forced to True
- start_index accounts for raft usage, beginning at index 1

## Concepts
- Cura post-processing plugin
- SearchAndReplace script
- gcode manipulation
- Python Script class execute pattern
- Cura post-processing script

## Files
- `https://github.com/Ultimaker/Cura/blob/main/plugins/PostProcessingPlugin/scripts/SearchAndReplace.py`

_Importance: 5 · Confidence: 1_
