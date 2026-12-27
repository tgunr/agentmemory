---
type: CommandRun
title: Freefall config lookup order and load_config discovered
description: Terminal command searched src/freefall/config.py for config loading patterns
resource: agentmemory://observation/obs_mxw1lmuv_548bd671af52
tags: ["configuration file lookup order", "load_config function", "INTERNAL_FIELDS", "config.toml", "commandrun"]
timestamp: 2026-12-20T16:10:33.847043+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the freefall configuration module to understand how config.toml is located and loaded. It confirmed the lookup order prioritizes user-level config at ~/.config/freefall/config.toml over defaults, identified the load_config entry point, and noted that certain internal fields are exclusively populated by load_config rather than config files.

## Facts
- Command ran in /Users/davec/Work/freefall with exit code 1
- Line 3: Lookup order is defaults, then ~/.config/freefall/config.toml
- Line 77: Path.home() / ".config" / "freefall" / "config.toml" is a config path
- Line 303: INTERNAL_FIELDS are set by load_config only, never from config file
- Line 542: def load_config( function definition exists

## Concepts
- configuration file lookup order
- load_config function
- INTERNAL_FIELDS
- config.toml

## Files
- `src/freefall/config.py`
- `~/.config/freefall/config.toml`

_Importance: 5 · Confidence: 1_
