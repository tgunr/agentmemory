---
type: CommandRun
title: Inspected Lua ConfigBox binding in ProjectApi.cpp
description: git show HEAD of src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
resource: agentmemory://observation/obs_mupqtj18_415a179e7cc1
tags: ["sol2 Lua C++ binding", "ConfigBox Lua usertype", "C++20 requires clauses", "variant visitation with overloaded", "commandrun"]
timestamp: 2026-10-01T16:23:02.296490+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 5
confidence: 1
---
# Summary

Ran a git show/grep command to inspect how Domain::ConfigBox is bound to Lua in ProjectApi.cpp. The output reveals the ConfigBox usertype registration with value/set methods, type-safe variant visitation, and exception handling for invalid preset items. This matters for understanding the Lua API surface exposed to preset/config scripting.

## Facts
- File path: src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp at HEAD commit
- Working directory context: /tmp/PS
- Lines 707-735 expose Domain::ConfigBox to Lua via sol2 new_usertype with sol::no_constructor
- ConfigBox has "value" getter (name string -> ExposedConfigValue) and "set" setter (name string, sol::object value)
- Getter uses Domain::overloaded with C++20 requires clauses to validate ExposedConfigValue variant membership
- Getter throws Biz::Lua::LuaException for missing keys or unsupported config types

## Concepts
- sol2 Lua C++ binding
- ConfigBox Lua usertype
- C++20 requires clauses
- variant visitation with overloaded

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 5 · Confidence: 1_
