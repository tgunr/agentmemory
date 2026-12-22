---
type: CommandRun
title: Read load_config function in freefall config.py
description: Terminal command: sed -n '540,600p' src/freefall/config.py
resource: agentmemory://observation/obs_mxxaweey_7b760b6a25e1
tags: ["configuration loading", "TOML parsing with tomllib", "environment variable overrides", "config validation", "commandrun"]
timestamp: 2026-12-21T13:18:38.842479+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command read lines 540-600 of src/freefall/config.py, revealing the load_config function that merges configuration from defaults, TOML files, environment variables (FREEFALL_ prefix), and runtime overrides. The function validates file types and sizes, coerces env values, and ensures data_dir and runs_dir are non-blank before returning a Config object.

## Facts
- Command executed successfully with exit_code 0
- Working directory: /Users/davec/Work/freefall
- Lines 540-600 of src/freefall/config.py contain the load_config function
- load_config signature: load_config(path: str | Path | None = None, overrides: dict[str, Any] | None = None, app_provider: str | None = None) -> Config
- Config priority: built-in defaults, config files (tomllib), environment variables (FREEFALL_ prefix), overrides
- Raises ConfigError if config path exists but is not a regular file, or exceeds MAX_CONFIG_BYTES
- Validates data_dir and runs_dir are not blank after loading
- Tracks named config sources in cfg.named frozenset

## Concepts
- configuration loading
- TOML parsing with tomllib
- environment variable overrides
- config validation

## Files
- `src/freefall/config.py`

_Importance: 5 · Confidence: 1_
