---
type: Search
title: No Hermes config env vars found in source
description: Searched ~/.hermes/hermes-agent src/hermes for HERMES_HOME, HERMES_PROFILE, config.yaml references
resource: agentmemory://observation/obs_mt4mwqs2_037896eb3af8
tags: ["environment variable configuration", "Hermes agent config", "配置环境变量", "search"]
timestamp: 2026-08-22T17:10:41.806514+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 3
confidence: 1
---
# Summary

A search was conducted across the Hermes agent source code to find references to HERMES_HOME, HERMES_PROFILE, and config.yaml configuration mechanisms. No matches were found in src/hermes/config.py or any other Python files under src/hermes/, suggesting these environment variables and config file patterns are not currently used or defined in the codebase.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent
- Searched src/hermes/config.py and all src/hermes/*.py files for HERMES_HOME, HERMES_PROFILE, config.yaml patterns
- Used grep with env/environ/getenv filters for environment variable reads
- Output was empty (only "---" separator), meaning zero matches found
- Exit code 0 indicates command completed successfully with no errors

## Concepts
- environment variable configuration
- Hermes agent config
- 配置环境变量

## Files
- `src/hermes/config.py`

_Importance: 3 · Confidence: 1_
