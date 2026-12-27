---
type: discovery
title: Inspected Hermes default config.yaml structure
description: ruamel.yaml CommentedMap with 9 top-level keys, no top-level model key
resource: agentmemory://observation/obs_mta74nmq_b061d6255d31
tags: ["YAML config", "ruamel.yaml", "Hermes agent config", "discovery"]
timestamp: 2026-08-26T14:35:34.176191+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 3
confidence: 1
---
# Summary

Loaded the Hermes default profile config to inspect its structure. The YAML is a CommentedMap preserving comments, and configuration is organized under keys like providers, agent, skills, memory, and mcp_servers rather than a flat model key.

## Facts
- File: /Users/davec/.hermes/profiles/default/config.yaml
- Parsed with ruamel.yaml as CommentedMap (comment-preserving)
- Top-level keys: command_allowlist, quick_commands, skills, memory, mcp_servers, plugins, providers, _config_version, agent
- No top-level 'model' key present

## Concepts
- YAML config
- ruamel.yaml
- Hermes agent config

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
