---
type: Search
title: platform_toolsets references found across codebase
description: grep search for platform_toolsets in Python and YAML files
resource: agentmemory://observation/obs_muo0eirz_ce35c5a2d50f
tags: ["platform_toolsets configuration", "toolset validation", "CLI/GUI toolset management", "search"]
timestamp: 2026-09-30T11:15:45.933753+00:00
source: agentmemory
session_id: 20260930_060532_5f863d
importance: 5
confidence: 1
---
# Summary

A grep search revealed that platform_toolsets is a configuration key used across multiple files to manage CLI and GUI toolset availability. It is written by the setup wizard in config.py, validated via _warn_invalid_platform_toolsets(), and referenced in eval scripts, bot mode probing, kanban tools, and the quick setup wizard. This indicates platform_toolsets is a central mechanism for controlling which tools are exposed per platform.

## Facts
- Command searched *.py and *.yaml files for "platform_toolsets" in /Users/davec/.hermes/hermes-agent
- Found references in persistence_live.py (lines 61, 146), bot_mode_probe.py (lines 387, 392), kanban_tools.py (line 55), setup_quick.py (lines 168, 172), and config.py (lines 1009, 1384, 1452-1464)
- platform_toolsets structure includes 'gui' and 'cli' keys with list values
- config.py line 1009 marks platform_toolsets as "written by the setup wizard"
- config.py has _warn_invalid_platform_toolsets() function that validates platform_toolsets entries
- setup_quick.py line 172 uses config.setdefault("platform_toolsets", {})["cli"] = sorted(keep) to persist CLI toolsets

## Concepts
- platform_toolsets configuration
- toolset validation
- CLI/GUI toolset management

## Files
- `./evals/desktop_bug_campaign/persistence_live.py`
- `./tools/bot_mode_probe.py`
- `./tools/kanban_tools.py`
- `./hermes_cli/setup_quick.py`
- `./hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
