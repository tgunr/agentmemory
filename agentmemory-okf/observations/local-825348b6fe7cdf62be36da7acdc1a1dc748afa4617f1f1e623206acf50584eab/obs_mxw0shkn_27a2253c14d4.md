---
type: Search
title: Search KiloCode provider references in providers and static catalog
description: Grepped for kilocode/kilo-auto/kilo.ai across hermes_cli/providers.py and models_catalog_static.py
resource: agentmemory://observation/obs_mxw0shkn_27a2253c14d4
tags: ["KiloCode provider", "aggregator provider", "model catalog alias mapping", "search"]
timestamp: 2026-12-20T15:47:53.975504+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

Searched both provider registry and static model catalog for KiloCode-related identifiers. KiloCode is registered as an aggregator provider keyed "kilocode" with base URL env var KILOCODE_BASE_URL, with several alias mappings and inclusion in aggregator provider sets. No kilo-auto or kilo.ai references exist in these files.

## Facts
- providers.py:58 defines "kilo" as HermesOverlay(is_aggregator=True, base_url_env_var="KILOCODE_BASE_URL")
- providers.py:124 maps aliases opencode/kilo to kilocode/kilo-code/kilo-gateway variants
- models_catalog_static.py:289 has a "kilocode" catalog entry; line 381 labels it "Kilo Code (Kilo Gateway API)"
- models_catalog_static.py:605-606 map aliases kilo/kilo-code/kilo-gateway to kilocode
- models_catalog_static.py:673 lists "kilocode" in _AGGREGATOR_PROVIDERS; line 709 also includes it
- No matches for "kilo-auto" or "kilo.ai" in either file

## Concepts
- KiloCode provider
- aggregator provider
- model catalog alias mapping

## Files
- `hermes_cli/providers.py`
- `hermes_cli/models_catalog_static.py`

_Importance: 3 · Confidence: 1_
