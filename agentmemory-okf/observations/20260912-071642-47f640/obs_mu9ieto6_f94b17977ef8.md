---
type: CommandRun
title: Located get_hermes_home definition and HERMES_HOME usages
description: Searched Hermes CLI, agent, and TUI gateway Python files for home-directory helpers
resource: agentmemory://observation/obs_mu9ieto6_f94b17977ef8
tags: ["HERMES_HOME directory resolution", "get_hermes_home", "commandrun"]
timestamp: 2026-09-20T07:43:20.498601+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A terminal search was run to find where `get_hermes_home` is defined and where `HERMES_HOME` is referenced across the Hermes codebase. The function lives in `hermes_cli/sessions_cmd.py`, is captured at import time into a module-level variable, and is used to construct the managed binary directory path. This establishes the canonical location for Hermes home directory resolution logic.

## Facts
- `get_hermes_home()` is defined in `hermes_cli/sessions_cmd.py:21`
- It is imported and assigned at `hermes_cli/sessions_cmd.py:26` and `hermes_cli/sessions_cmd.py:49` as `_hermes_home = _HERMES_HOME_AT_IMPORT = get_hermes_home()`
- Used at line 219 to build `managed_bin = str(Path(get_hermes_home()) / "bin")`
- Reference to HERMES_HOME issue #40677 appears at line 240
- Line 382 discusses HERMES_HOME with a context-local override
- Second grep against `tui_gateway/server.py` returned no visible matches in the truncated output

## Concepts
- HERMES_HOME directory resolution
- get_hermes_home

## Files
- `hermes_cli/sessions_cmd.py`
- `tui_gateway/server.py`

_Importance: 4 · Confidence: 1_
