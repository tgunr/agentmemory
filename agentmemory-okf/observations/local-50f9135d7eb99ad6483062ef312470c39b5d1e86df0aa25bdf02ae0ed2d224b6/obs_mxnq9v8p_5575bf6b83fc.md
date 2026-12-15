---
type: Search
title: Search for fallback_providers pattern
description: Searching configuration files for fallback_providers usage
resource: agentmemory://observation/obs_mxnq9v8p_5575bf6b83fc
tags: ["regex over-matching", "YAML configuration", "fallback_providers", "config layering", "search"]
timestamp: 2026-12-14T20:31:19.657782+00:00
source: agentmemory
session_id: local-50f9135d7eb99ad6483062ef312470c39b5d1e86df0aa25bdf02ae0ed2d224b6
importance: 4
confidence: 1
---
# Summary

The search identified how fallback_providers is used in config.yaml and documented a regex caveat for YAML editing in the hermes-config-layering documentation. This is important for understanding potential side effects when automating config updates.

## Facts
- Found 5 matches in 2 files within /Users/davec/.hermes
- regex pattern `models:.*?(?=\\nfallback_providers:)` with DOTALL flag used in editing-config-yaml.md
- regex caveat noted: pattern can over-match if fallback_providers appears earlier or nesting differs
- /Users/davec/.hermes/config.yaml contains `fallback_providers: []` at line 295

## Concepts
- regex over-matching
- YAML configuration
- fallback_providers
- config layering

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-config-layering/references/editing-config-yaml.md`
- `/Users/davec/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
