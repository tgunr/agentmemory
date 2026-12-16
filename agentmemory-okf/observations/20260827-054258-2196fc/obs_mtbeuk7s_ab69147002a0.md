---
type: discovery
title: Locate and inspect _expand_env_vars implementation
description: Searching for environment variable expansion logic in hermes_cli
resource: agentmemory://observation/obs_mtbeuk7s_ab69147002a0
tags: ["environment variable expansion", "recursive traversal", "regex substitution", "configuration management", "discovery"]
timestamp: 2026-08-27T10:59:26.290800+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 5
confidence: 1
---
# Summary

The agent searched for the definition of _expand_env_vars to understand how configuration files handle environment variable interpolation. The implementation uses recursion to traverse objects and regex to perform the substitution.

## Facts
- Function _expand_env_vars is defined in /Users/davec/.hermes/hermes-agent/hermes_cli/config.py at line 2692
- The function recursively processes strings to expand ${VAR} or ${env:VAR} patterns using re.sub and _env_expand_match
- It supports nested structures including dicts and lists
- Unresolved references are kept verbatim for later detection

## Concepts
- environment variable expansion
- recursive traversal
- regex substitution
- configuration management

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
