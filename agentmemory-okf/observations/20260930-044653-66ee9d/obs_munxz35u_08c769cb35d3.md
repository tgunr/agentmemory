---
type: CommandRun
title: Hermes cache contains kilo.ai model metadata and kilocode skills
description: Searched ~/.hermes/cache JSON files for 'kilo' entries
resource: agentmemory://observation/obs_munxz35u_08c769cb35d3
tags: ["kilo.ai gateway models", "kilocode skills", "Hermes cache", "model metadata caching", "commandrun"]
timestamp: 2026-09-30T10:07:46.624402+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to list Hermes cache contents and search JSON files for 'kilo' references. Discovered kilo.ai model metadata cached from an API gateway endpoint, including several auto-routing models with large context windows. Also found kilocode skills in banner_snapshot.json, indicating skill-based tooling is cached locally.

## Facts
- Cache directory ~/.hermes/cache/ contains endpoint_model_metadata.json, banner_snapshot.json, and other cache files
- endpoint_model_metadata.json contains kilo.ai gateway models at https://api.kilo.ai/api/gateway/models
- kilo-auto/efficient: context_length 1000000, max_completion_tokens 65536
- kilo-auto/free: context_length 256000, max_completion_tokens 32768, pricing all zeros
- kilo-auto/frontier: context_length 1000000, max_completion_tokens 128000
- kilo-auto/balanced: context_length 1000000, max_completion_tokens 65536
- kilo-auto/small: context_length 262144, max_completion_tokens 32768, prompt price 0.00000005
- banner_snapshot.json contains kilocode skill category with 10 skills including mcp-builder, wrangler, sandbox-*

## Concepts
- kilo.ai gateway models
- kilocode skills
- Hermes cache
- model metadata caching

## Files
- `/Users/davec/.hermes/cache/endpoint_model_metadata.json`
- `/Users/davec/.hermes/cache/banner_snapshot.json`

_Importance: 5 · Confidence: 1_
