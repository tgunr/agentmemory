---
type: Search
title: Searched Hermes config.yaml for provider configuration keys
description: post_tool_call hook, search_files on /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_msaxs20p_7dfcaa55db5c
tags: ["YAML config search", "provider configuration", "Hermes profile config", "agentmemory provider", "search"]
timestamp: 2026-08-01T22:21:53.585720+00:00
source: agentmemory
session_id: 20260801_110155_a90f10
importance: 3
confidence: 1
---
# Summary

A file content search was performed on the Hermes default profile config.yaml to locate provider-related configuration entries. The 14 matches reveal the active memory provider is agentmemory, along with memory toggles, char limits, flush interval, nudge interval, and sub-config sections for agentmemory and mcp-router.

## Facts
- Pattern matched: ^providers:|^  [a-z_-]+:
- Total matches: 14
- Matched keys include route, session-transfer, external_dirs, memory_enabled: true, user_profile_enabled: true, write_approval: false
- memory_char_limit: 2200, user_char_limit: 1375, provider: agentmemory
- flush_min_turns: 6, nudge_interval: 10, agentmemory block, mcp-router block, enabled key
- Active memory provider is agentmemory with flush and nudge tuning parameters

## Concepts
- YAML config search
- provider configuration
- Hermes profile config
- agentmemory provider

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
