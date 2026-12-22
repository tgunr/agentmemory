---
type: CommandRun
title: Grep reveals FREEFALL_ environment variable config pattern in config.py
description: Searched src/freefall/config.py for environment and prefix references
resource: agentmemory://observation/obs_mxxawblm_e8fab275eef3
tags: ["environment variable configuration", "configuration precedence", "TOML config file", "commandrun"]
timestamp: 2026-12-21T13:18:35.194266+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal grep of src/freefall/config.py examined how the freefall application handles environment variables and configuration precedence. The output confirms a layered configuration model where TOML files, FREEFALL_* environment variables, and CLI flags override built-in defaults, with API keys referenced only by name rather than stored in config.

## Facts
- Command ran in /Users/davec/Work/freefall with exit code 0
- Configuration loads from TOML file, environment (FREEFALL_*), and CLI flags in that precedence order
- API keys are never stored in config; config only names environment variables
- Line 174: cleartext_ok reads FREEFALL_ALLOW_CLEARTEXT_BASE_URL == "1"
- Line 338: vendor base URL read via os.environ.get(f"FREEFALL_{vendor.upper().replace('-', '_')}_BASE_URL")
- Config precedence: built-in defaults, then config files, then environment, then CLI overrides

## Concepts
- environment variable configuration
- configuration precedence
- TOML config file

## Files
- `src/freefall/config.py`

_Importance: 5 · Confidence: 1_
