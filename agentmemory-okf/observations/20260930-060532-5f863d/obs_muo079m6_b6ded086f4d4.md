---
type: discovery
title: Hermes agent TOOLSETS configuration discovered
description: toolsets.py in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muo079m6_b6ded086f4d4
tags: ["toolsets configuration", "Hermes agent tools", "TOOLSETS dictionary", "discovery"]
timestamp: 2026-09-30T11:10:07.468034+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 5
confidence: 1
---
# Summary

A terminal grep and file listing revealed the Hermes agent's toolset configuration module. The TOOLSETS dictionary maps named toolsets to lists of individual tool capabilities, organized by domain (web, vision, browser, kanban, etc.). This establishes the available tool inventory and grouping structure used by the Hermes agent platform.

## Facts
- File toolsets.py exists at /Users/davec/.hermes/hermes-agent/toolsets.py
- TOOLSETS dictionary defined at line 77, built with helper function _ts()
- Tool categories include web, search, x_search, vision, video, image_gen, video_gen, browser tools, kanban tools, feishu tools, computer_use, and more
- Line 64 docstring: _HERMES_CORE_TOOLS minus excluded tools (and kanban_* unless kanban=True), order preserved
- Line 59: hermes-* platform bundle = shared core tools plus optional platform extras
- Individual tool names listed include web_search, web_extract, terminal, process_manage, read_file, write_file, patch, search_files, vision_analyze, image_generate, and many others

## Concepts
- toolsets configuration
- Hermes agent tools
- TOOLSETS dictionary

## Files
- `/Users/davec/.hermes/hermes-agent/toolsets.py`

_Importance: 5 · Confidence: 1_
