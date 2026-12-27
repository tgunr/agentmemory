---
type: CommandRun
title: Investigated active profile resolution in Hermes agent
description: grep and sed on hermes_constants.py and hermes_cli/profiles.py
resource: agentmemory://observation/obs_mtf9xalg_37dc388072ce
tags: ["active profile resolution", "HERMES_HOME environment variable", "hermes_cli/profiles.py", "get_hermes_home", "commandrun"]
timestamp: 2026-08-30T03:52:40.414046+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 5
confidence: 1
---
# Summary

Ran grep and sed to trace how the active profile and Hermes home directory are resolved. Found that get_hermes_home() is the single source of truth for the home directory, checking override, env var, then platform default. The active_profile sticky file lives at the default hermes home and is consulted by get_active_profile_name(), which defaults to "default" if no active profile is set.

## Facts
- get_hermes_home() is defined at hermes_constants.py:114
- Resolution order: set_hermes_home_override() → HERMES_HOME env var → platform-native default
- When HERMES_HOME is unset but active_profile indicates non-default profile, logs one-shot warning to errors.log
- _get_active_profile_path() returns _get_default_hermes_home() / "active_profile" (profiles.py:301-303)
- get_active_profile_name() is called at profiles.py:1089 with fallback to "default"

## Concepts
- active profile resolution
- HERMES_HOME environment variable
- hermes_cli/profiles.py
- get_hermes_home

## Files
- `hermes_constants.py`
- `hermes_cli/profiles.py`

_Importance: 5 · Confidence: 1_
