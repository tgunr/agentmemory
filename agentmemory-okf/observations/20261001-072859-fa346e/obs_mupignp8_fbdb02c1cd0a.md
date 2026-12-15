---
type: Search
title: PrusaSlicer 3.0 Plugin Architecture Discovery
description: Researching documentation and implementation for new PrusaSlicer plugin system
resource: agentmemory://observation/obs_mupignp8_fbdb02c1cd0a
tags: ["Lua plugin system", "programmatic project generation", "PrusaSlicer 3.0 architecture", "project.plugin", "search"]
timestamp: 2026-10-01T12:29:04.889827+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 7
confidence: 1
---
# Summary

The search identified that PrusaSlicer 3.0 utilizes a Lua-based plugin system for programmatic project generation. This is a significant architectural shift designed to allow users to create tools like calibration print generators without modifying the core source code.

## Facts
- PrusaSlicer 3.0 introduces a new plugin system to allow community extensions without forking the core software.
- Plugins are implemented using Lua and are currently considered experimental and subject to breaking changes.
- Current plugin type is `project.plugin`, which focuses on programmatically creating objects and projects.
- The API allows plugins to define inputs; PrusaSlicer dynamically builds a parameter input dialog based on these definitions.
- The plugin architecture currently revolves around adding new items to the scene rather than manipulating existing ones.
- A community plugin marketplace is planned for future releases.

## Concepts
- Lua plugin system
- programmatic project generation
- PrusaSlicer 3.0 architecture
- project.plugin

_Importance: 7 · Confidence: 1_
