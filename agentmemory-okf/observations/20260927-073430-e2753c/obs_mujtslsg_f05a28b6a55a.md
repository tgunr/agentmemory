---
type: discovery
title: getSmallModel call sites in kilo bundle
description: Search of /tmp/kilo-strings.txt for Provider.getSmallModel usage
resource: agentmemory://observation/obs_mujtslsg_f05a28b6a55a
tags: ["Provider.getSmallModel", "default model resolution", "title generation", "minified bundle", "discovery"]
timestamp: 2026-09-27T12:59:41.005696+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

The search revealed that Provider.getSmallModel selects a smaller model for derived operations such as title generation and default model resolution. It honors an explicit config.small_model value, then falls back to candidate model matching or the default model. This clarifies where small-model selection occurs in the minified Kilo bundle.

## Facts
- Command searched /tmp/kilo-strings.txt for getSmallModel and printed the first 10 matches.
- Call sites use the pattern (getSmallModel(providerID)) ?? (getModel(providerID, modelID)).
- getSmallModel is used in title-generation and default-model resolution paths.
- The implementation first checks config.small_model.
- Fallback candidate arrays include "gpt-5", "claude-sonnet-4", and "big-pickle".
- Two similar bundled implementations were found near offsets 26280257 and 49235287.

## Concepts
- Provider.getSmallModel
- default model resolution
- title generation
- minified bundle

## Files
- `/tmp/kilo-strings.txt`

_Importance: 5 · Confidence: 1_
