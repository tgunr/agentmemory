---
type: Search
title: Search cost tier documentation
description: Searching for cost tier and cost_tier usage in documentation
resource: agentmemory://observation/obs_mudylos8_9788d8d0ba9a
tags: ["Auto Router", "cost tier", "plugin id", "model routing", "search"]
timestamp: 2026-09-23T10:27:39.318551+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The search identified how to implement cost tiering for the OpenRouter Auto Router. It clarified the specific plugin IDs required for different router slugs and the valid cost band values.

## Facts
- Auto Router has two slugs: `openrouter/auto` and `openrouter/auto-beta`.
- The `auto-beta` slug requires the plugin id `auto-beta-router` instead of `auto-router`.
- The `cost_tier` setting accepts values: `low`, `medium`, `high`, `xhigh`, or `max`.
- `cost_tier` acts as a band (excluding models both above and below the tier), not just a ceiling.
- The setting `cost_quality_tradeoff` is deprecated in favor of `cost_tier`.
- Setting `cost_tier` in the request is passed via the `plugins` array (e.g., `[{ id: 'auto-router', cost_tier: 'medium' }]`).

## Concepts
- Auto Router
- cost tier
- plugin id
- model routing

## Files
- `/tmp/or_auto.md`

_Importance: 5 · Confidence: 1_
