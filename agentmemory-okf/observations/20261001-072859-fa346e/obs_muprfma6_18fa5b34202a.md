---
type: discovery
title: Lua API bindings for Mesh and ModelElement discovered
description: Inspected ProjectApi.cpp usertype registrations via git show
resource: agentmemory://observation/obs_muprfma6_18fa5b34202a
tags: ["Lua C++ bindings", "sol2 usertype registration", "Slic3r Lua API", "discovery"]
timestamp: 2026-10-01T16:40:12.939089+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

Extracted the Lua C++ bindings for Mesh and ModelElement from the Slic3r ProjectApi.cpp source. Mesh exposes translate and bounds methods to Lua, while ModelElement exposes a read-only type property; neither can be constructed from Lua. This reveals the current Lua API surface available to scripts.

## Facts
- File: src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp
- Mesh bound at line 691: new_usertype<Mesh>("Mesh", sol::no_constructor, "translate", &Mesh::translate, "bounds", &Mesh::bounds)
- ModelElement bound at line 696: new_usertype<ModelElement>("ModelElement", sol::no_constructor, "type", sol::property(&ModelElement::type))
- Both types use sol::no_constructor (no Lua-side construction); Mesh exposes translate() and bounds(), ModelElement exposes read-only type property
- Binding library is sol2 (sol::new_usertype, sol::property)

## Concepts
- Lua C++ bindings
- sol2 usertype registration
- Slic3r Lua API

## Files
- `src/slic3r-shared/src/Slic3r/App/Lua/ProjectApi.cpp`

_Importance: 4 · Confidence: 1_
