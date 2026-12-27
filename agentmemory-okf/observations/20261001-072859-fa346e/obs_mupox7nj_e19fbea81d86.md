---
type: FileRead
title: Read ProjectApi.cpp Lua API registration (lines 655-704)
description: Slic3r-shared Lua bindings continued; exposing BoundingBox, Mesh, ModelElement, ConfigBox usertypes
resource: agentmemory://observation/obs_mupox7nj_e19fbea81d86
tags: ["Lua API bindings", "sol2 usertype registration", "C++ to Lua bridging", "Slic3r Lua scripting", "BoundingBox geometry", "Mesh translate/bounds", "fileread"]
timestamp: 2026-10-01T15:29:54.938587+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 2
confidence: 1
---
# Summary

The agent read a chunk of Slic3r's ProjectApi.cpp to inspect the Lua API bindings for the project script API. The snippet documents and registers several user types (BoundingBox, Mesh, ModelElement, ConfigBox) via sol2 usertypes. This matters for understanding how Lua scripting interacts with mesh geometry and config presets in Slic3r.

## Facts
- Read lines 655-704 of /tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp (file has 1052 lines total, 36759 bytes; truncated, next chunk at offset 705).
- BoundingBox is registered with sol::no_constructor and exposes min_x, min_y, min_z, max_x, max_y, max_z as sol::property read-only fields; documentation comment block precedes registration.
- Mesh is registered with sol::no_constructor and methods Mesh:translate(x, y, z) and Mesh:bounds() returning a BoundingBox; registered via state.new_usertype<Mesh>.
- ModelElement is registered with a single property "type" (integer element type identifier) using sol::no_constructor.
- ConfigBox has a value(name) method documented to return boolean|integer|number|string|table for a config key.
- Code is part of ProjectApi::register_api(Biz::Lua::LuaEngine& lua) which obtains lua.state() and uses the sol2 library for C++/Lua bindings.

## Concepts
- Lua API bindings
- sol2 usertype registration
- C++ to Lua bridging
- Slic3r Lua scripting
- BoundingBox geometry
- Mesh translate/bounds

## Files
- `/tmp/PS/src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 2 · Confidence: 1_
