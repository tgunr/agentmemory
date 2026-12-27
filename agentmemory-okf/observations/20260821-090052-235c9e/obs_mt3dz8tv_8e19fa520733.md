---
type: CommandRun
title: Grep config loading patterns in methods_tools.py
description: Searched for _load_cfg, config_path, _hermes_home references
resource: agentmemory://observation/obs_mt3dz8tv_8e19fa520733
tags: ["configuration loading", "hermes_home override", "config path management", "commandrun"]
timestamp: 2026-08-21T20:12:55.790001+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

A terminal grep searched methods_tools.py for configuration loading and hermes home directory references. Results show widespread use of hermes_constants override functions (set_hermes_home_override, reset_hermes_home_override) across lines 1210-1861, with line 1499 explicitly building a config.yaml path from _hermes_home. This indicates configuration home directory override logic is distributed throughout the file.

## Facts
- Command: grep -n "def _load_cfg|config_path|_hermes_home" /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py | head -10
- Matched lines span 1210-1861 in methods_tools.py
- Line 1499 references [_hermes_home / "config.yaml"] as config file path
- Multiple imports of hermes_constants: reset_hermes_home_override, set_hermes_home_override
- Exit code 0, no errors

## Concepts
- configuration loading
- hermes_home override
- config path management

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
