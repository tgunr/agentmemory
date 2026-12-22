---
type: Search
title: Found config load functions and profile env var injection in config.py
description: hermes_cli/config.py
resource: agentmemory://observation/obs_mta0hglo_e02d32a769c5
tags: ["configuration caching", "deepcopy vs readonly fast-path", "profile environment variables", "hermes_cli", "search"]
timestamp: 2026-08-26T11:29:34.281194+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 5
confidence: 1
---
# Summary

A file search in hermes_cli/config.py located the core configuration loading functions. load_config() provides a safe cached deepcopy for callers that mutate config, while load_config_readonly() is a faster read-only path whose result must never be mutated. The module also injects provider profile environment variables once at import time.

## Facts
- load_config() is defined at line 3423 and returns a defensive deepcopy of the cached config keyed by str(config_path)
- load_config_readonly() is defined at line 3440 and returns the live cached dict directly without deepcopy; mutating it corrupts the in-process cache for all callers
- _inject_profile_env_vars() at line 5944 populates OPTIONAL_ENV_VARS from provider profiles once at module load time and is idempotent
- The config cache uses (mtime_ns, size) for invalidation and matters in agent-loop hot spots like get_provider_request_timeout

## Concepts
- configuration caching
- deepcopy vs readonly fast-path
- profile environment variables
- hermes_cli

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
