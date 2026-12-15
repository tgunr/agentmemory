---
type: Observation
title: Update provider-catalogs skill and documentation
description: Patching provider-catalogs and creating reference documentation
resource: agentmemory://observation/obs_mvjlbkar_87f51a6fd900
tags: ["model endpoints vs product bundles", "OpenAI-compatible API", "agent runtime configuration", "metered API access", "observation"]
timestamp: 2026-10-22T13:42:11.234719+00:00
source: agentmemory
session_id: 20261022_083459_a05ab0
importance: 6
confidence: 1
---
# Summary

The skill 'provider-catalogs' was updated to prevent users from mistaking consumer AI subscriptions for API access. A new reference file was created to provide a detailed comparison between product-surface bundles and true model endpoints.

## Facts
- Patched 'provider-catalogs' to include distinction between consumer plan bundles and model endpoints.
- Created 'references/ai-plan-bundles.md' to map AI plan features against agent runtime requirements.
- Established 'The endpoint test' criteria: base URL, OpenAI-compatible surface, and usable key.
- Linting warnings noted a dangling reference in provider-catalogs and missing metadata/sections in the new reference file.

## Concepts
- model endpoints vs product bundles
- OpenAI-compatible API
- agent runtime configuration
- metered API access

## Files
- `references/ai-plan-bundles.md`

_Importance: 6 · Confidence: 1_
