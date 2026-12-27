---
type: file_write
title: Write pytest env dump plugin for ollama auth debugging
description: /Users/davec/.hermes/profiles/develop/cache/scratch/envdump.py
resource: agentmemory://observation/obs_mxw1n79k_2aeeefd2a545
tags: ["pytest plugin", "environment debugging", "ollama authorization header", "freefall config", "file_write"]
timestamp: 2026-12-20T16:11:46.952464+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A pytest hook plugin was written to capture environment state at the first test failure, aimed at debugging why ollama requests might carry an Authorization header. It collects sensitive-looking env vars, freefall configuration values (key_envs, keys, api_key source), and local config file contents to diagnose potential authentication leaks.

## Facts
- Wrote 1259-byte pytest plugin to /Users/davec/.hermes/profiles/develop/cache/scratch/envdump.py
- Plugin dumps env vars containing "KEY" or starting with "FREEFALL" on test failure
- Prints freefall Config key_envs (ollama, kilo), keys, and api_key_source("ollama")
- Prints cwd, freefall.toml existence, and ~/.config/freefall/config.toml existence and content
- Lint status ok; dirs created; verified true

## Concepts
- pytest plugin
- environment debugging
- ollama authorization header
- freefall config

## Files
- `/Users/davec/.hermes/profiles/develop/cache/scratch/envdump.py`

_Importance: 5 · Confidence: 1_
