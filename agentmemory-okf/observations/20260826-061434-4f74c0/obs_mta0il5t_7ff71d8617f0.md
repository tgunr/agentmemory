---
type: Search
title: Search for _load_config_impl in config.py
description: Locating the implementation of the internal config loading function
resource: agentmemory://observation/obs_mta0il5t_7ff71d8617f0
tags: ["config loading", "thread safety", "file change detection", "python Dict[str, Any]", "search"]
timestamp: 2026-08-26T11:30:26.844961+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

The search successfully located the _load_config_impl function in the hermes_cli config module. This function is responsible for loading the configuration from disk while ensuring thread safety and tracking file state via a signature.

## Facts
- Function _load_config_impl is defined at line 3634 of config.py
- Implementation uses a threading lock _CONFIG_LOCK
- It calls ensure_hermes_home() and get_config_path()
- Calculates a user_sig using st_mtime_ns and st_size for change detection

## Concepts
- config loading
- thread safety
- file change detection
- python Dict[str, Any]

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
