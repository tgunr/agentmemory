---
type: CommandRun
title: Validated MCP lazy servers and platform_toolsets across Hermes profiles
description: Ran Python script in ~/.hermes to check 7 YAML configs for leftover tools and cache completeness
resource: agentmemory://observation/obs_mxmaabfk_a31b7ef2ecf8
tags: ["YAML config validation", "MCP servers", "lazy loading", "schema cache", "platform_toolsets cleanup", "commandrun"]
timestamp: 2026-12-13T20:16:00.608042+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A validation script inspected Hermes configuration YAMLs to confirm deprecated platform_toolsets were removed and that all lazy-enabled MCP servers had corresponding schema cache entries. Every profile passed with no leftover tools, and only the worker profile had two servers (atlassian, ollama-router) not reflected in its cache, indicating a minor cache sync gap.

## Facts
- Command ran for 910ms with exit code 0, auto-approved via saved 'always' approval
- Checked config.yaml and profiles/{ai,cc,designer,ollama,systems,worker}/config.yaml
- No leftover discord/google_chat/teams platform_toolsets found in any config (all '-')
- All profiles have mcp_schema_cache.json; enabled lazy servers all present in cache except worker
- profiles/worker/config.yaml missing cache entries for: atlassian, ollama-router
- Largest cache: config.yaml (24 entries); smallest: profiles/designer (14 entries)

## Concepts
- YAML config validation
- MCP servers
- lazy loading
- schema cache
- platform_toolsets cleanup

## Files
- `config.yaml`
- `profiles/ai/config.yaml`
- `profiles/cc/config.yaml`
- `profiles/designer/config.yaml`
- `profiles/ollama/config.yaml`
- `profiles/systems/config.yaml`
- `profiles/worker/config.yaml`

_Importance: 5 · Confidence: 1_
