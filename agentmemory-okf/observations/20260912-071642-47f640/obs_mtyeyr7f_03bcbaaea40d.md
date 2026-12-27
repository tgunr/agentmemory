---
type: discovery
title: Kilo Gateway Model Catalog provider-catalogs skill view
description: Viewing references/kilo-gateway-models.md for model routing and Hermes integration details
resource: agentmemory://observation/obs_mtyeyr7f_03bcbaaea40d
tags: ["Kilo Gateway auto-routing models", "kilocode Hermes provider integration", "KILOCODE_API_KEY authentication", "provider-catalogs skill", "discovery"]
timestamp: 2026-09-12T13:21:24.024517+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

The skill_view retrieved the Kilo Gateway Model Catalog reference, documenting auto-routing model tiers, pricing, auth requirements, routing pools, and Hermes integration. The efficient tier was added after the original lineup and is now the configured default. This matters for routing decisions and authentication setup in the kilocode provider.

## Facts
- Catalog last refreshed 2026-07-15 via curl https://api.kilo.ai/api/gateway/v1/models
- Auto-routing tiers: kilo-auto/frontier ($5.00/$25.00 per M), kilo-auto/balanced ($0.325/$1.95), kilo-auto/efficient ($0.325/$1.95), kilo-auto/small ($0.05/$0.40), kilo-auto/free (free)
- efficient pool contains 15 models including anthropic/claude-sonnet-5, openai/gpt-5.5, qwen/qwen3.7-max, x-ai/grok-build-0.1
- free pool contains stepfun/step-3.7-flash:free and tencent/hy3:free
- balanced and frontier return 401 PAID_MODEL_AUTH_REQUIRED without paid account; free and small work with KILOCODE_API_KEY only
- Hermes kilocode provider config: provider: kilocode, default: kilo-auto/efficient, base_url: https://api.kilo.ai/api/gateway, key: KILOCODE_API_KEY (not KILO_API_KEY)
- Bundled provider plugin at ~/.hermes/hermes-agent/plugins/model-providers/kilocode/__init__.py
- 2026-06-12 session tested balanced/frontier (failed 401) and free/small (worked); 2026-07-15 user configured kilo-auto/efficient as current default

## Concepts
- Kilo Gateway auto-routing models
- kilocode Hermes provider integration
- KILOCODE_API_KEY authentication
- provider-catalogs skill

## Files
- `references/kilo-gateway-models.md`

_Importance: 4 · Confidence: 1_
