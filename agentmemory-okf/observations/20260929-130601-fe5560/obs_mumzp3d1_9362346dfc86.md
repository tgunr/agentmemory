---
type: CommandRun
title: Config search for bang knob and SESSION_PLATFORM
description: Python code searched hermes-agent config and tui_gateway/desktop sources
resource: agentmemory://observation/obs_mumzp3d1_9362346dfc86
tags: ["configuration defaults", "environment variables", "tui_gateway", "desktop platform", "commandrun"]
timestamp: 2026-09-29T18:08:13.379095+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

The agent ran Python code to investigate whether a config knob exists for "bang" and how tui_gateway/desktop sets platform environment variables. No "bang" config was found in config_defaults.py. SESSION_PLATFORM has no exact matches in tui_gateway but appears case-insensitively in three files, suggesting casing differences. No matches were found in desktop src for either casing variant.

## Facts
- Search for 'bang' in config_defaults.py returned 0 matches
- Search for 'SESSION_PLATFORM' in tui_gateway returned 0 exact matches but 10 case-insensitive matches across methods_tools.py, session_workdir.py, and server.py
- Search for 'SESSION_PLATFORM|session_platform' in apps/desktop/src returned 0 matches
- Execution used hermes_tools.search_files, exit code 0, 3 tool calls made

## Concepts
- configuration defaults
- environment variables
- tui_gateway
- desktop platform

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_workdir.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src`

_Importance: 4 · Confidence: 1_
