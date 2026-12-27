---
type: CommandRun
title: Inspect PluginParamValue types in Plugin.hpp
description: Grep revealed plugin parameter value and definition structures
resource: agentmemory://observation/obs_mupoya3l_f66d639151c0
tags: ["C++ std::variant", "plugin parameters", "commandrun"]
timestamp: 2026-10-01T15:30:44.767251+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 3
confidence: 1
---
# Summary

The terminal command searched for lua_template paths and then grepped Plugin.hpp for PluginParamValue. The grep output showed the core C++ types used for plugin parameters and plugin metadata.

## Facts
- Command searched /tmp/PS for paths containing lua_template and produced no matching paths before the separator.
- PluginParamValue is defined as std::variant<bool, int, double, std::string>.
- PluginParamValueMap is defined as std::map<std::string, PluginParamValue>.
- PluginParamDef contains name, label, type, and optional default_value of type PluginParamValue.
- PluginMeta contains id, type, optional title, menu, and params.

## Concepts
- C++ std::variant
- plugin parameters

## Files
- `src/slic3r-shared/include/Slic3r/App/Lua/Plugin.hpp`

_Importance: 3 · Confidence: 1_
