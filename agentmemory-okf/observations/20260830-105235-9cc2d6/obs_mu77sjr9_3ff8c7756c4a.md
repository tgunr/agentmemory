---
type: Search
title: Found config loading and caching functions in config.py
description: Searched hermes_cli/config.py for load_config and cache-related patterns
resource: agentmemory://observation/obs_mu77sjr9_3ff8c7756c4a
tags: ["config loading", "configuration caching", "hermes CLI", "search"]
timestamp: 2026-09-18T17:10:32.707503+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 3
confidence: 1
---
# Summary

A file search in the Hermes CLI located four references to configuration loading and caching logic within config.py. The matches include two public loader functions and a cache signature helper that is invoked elsewhere in the file, identifying where the CLI reads and caches its configuration.

## Facts
- Pattern "def load_config|_config_cache|lru_cache" returned 4 matches in /Users/davec/.hermes/hermes-agent/hermes_cli/config.py
- load_config() defined at line 2056
- load_config_readonly() defined at line 2063
- _load_config_cache_sig(config_path: Path) defined at line 2181
- _load_config_cache_sig(config_path) called at line 2262

## Concepts
- config loading
- configuration caching
- hermes CLI

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 3 · Confidence: 1_
