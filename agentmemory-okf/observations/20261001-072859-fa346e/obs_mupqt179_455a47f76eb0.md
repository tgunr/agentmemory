---
type: discovery
title: VolumeType is exposed to Lua as an enum in ProjectApi.cpp
description: Slic3r Lua API binding investigation
resource: agentmemory://observation/obs_mupqt179_455a47f76eb0
tags: ["Lua API binding", "sol2 enum registration", "ModelVolumeType", "discovery"]
timestamp: 2026-10-01T16:22:39.185901+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Confirmed that Domain::ModelVolumeType is exposed to Lua through sol2 state.new_enum in ProjectApi.cpp. The enum maps six C++ volume types to Lua names, enabling Lua scripts to specify volume types when adding model elements. This matters for Lua API compatibility and scripting volume creation.

## Facts
- VolumeType enum is registered with Lua at src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp lines 809-831
- Lua enum values: Solid (MODEL_PART), Negative (NEGATIVE_VOLUME), Modifier (PARAMETER_MODIFIER), SupportBlocker (SUPPORT_BLOCKER), SupportEnforcer (SUPPORT_ENFORCER), Invalid (INVALID)
- add_volume function takes ModelVolumeType parameter at line 361
- vol_type is read via def.get_or at line 279 with conditional PARAMETER_MODIFIER vs MODEL_PART default
- File path: src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp

## Concepts
- Lua API binding
- sol2 enum registration
- ModelVolumeType

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 5 · Confidence: 1_
