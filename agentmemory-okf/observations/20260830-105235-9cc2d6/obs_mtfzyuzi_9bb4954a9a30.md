---
type: CommandRun
title: Locate hermes_constants and usage of get_hermes_home
description: Investigating directory structure and constant definitions in hermes-agent
resource: agentmemory://observation/obs_mtfzyuzi_9bb4954a9a30
tags: ["path management", "centralized constants", "Python imports", "commandrun"]
timestamp: 2026-08-30T16:01:43.514067+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

The command searched for the definition of `get_hermes_home` and traced its usage. It confirmed that `hermes_constants.py` serves as a central location for home directory logic and constants, frequently imported by the CLI config and various plugins.

## Facts
- The function `get_hermes_home` is defined in `./hermes_constants.py`.
- `hermes_constants.py` is located at the root of the project directory.
- `hermes_cli/config.py` imports `get_hermes_home` and `get_process_hermes_home` from `hermes_constants`.
- Multiple plugins and scripts (e.g., `google_chat/oauth.py`, `disk_cleanup.py`, `profile-tui.py`) depend on `hermes_constants.py`.

## Concepts
- path management
- centralized constants
- Python imports

## Files
- `~/.hermes/hermes-agent/hermes_constants.py`
- `~/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
