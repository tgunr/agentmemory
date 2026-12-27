---
type: FileRead
title: Kilo Gateway Model Catalog reference file
description: Model tiers, pricing, routing pools, and Hermes integration config
resource: agentmemory://observation/obs_mwupyua3_ec48e1e138b3
tags: ["Kilo Gateway", "auto-routing models", "provider catalog", "Hermes integration", "model pricing tiers", "fileread"]
timestamp: 2026-11-24T13:17:26.091013+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 4
confidence: 1
---
# Summary

Read the Kilo Gateway model catalog reference documenting five auto-routing tiers with pricing, context windows, auth requirements, and routing pools. Includes Hermes integration config (provider kilocode, default kilo-auto/efficient) and session history showing balanced/frontier failed with 401 while free/small worked.

## Facts
- File at /Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-gateway-models.md (57 lines)
- Five auto-routing tiers: frontier (1M ctx, $5/$25 per M), balanced (1M ctx, $0.325/$1.95), efficient (1M ctx, $0.325/$1.95), small (262K ctx, $0.05/$0.40), free (256K ctx, free)
- balanced and frontier require paid account (401 PAID_MODEL_AUTH_REQUIRED); free and small work with KILOCODE_API_KEY only
- efficient routing pool includes 16 models (claude-opus-4.8, gpt-5.5, gemini-3.5-flash, etc.); free pool has step-3.7-flash:free and hy3:free
- Hermes config uses provider: kilocode, default: kilo-auto/efficient, base_url: https://api.kilo.ai/api/gateway
- Env var is KILOCODE_API_KEY (not KILO_API_KEY); plugin at ~/.hermes/hermes-agent/plugins/model-providers/kilocode/__init__.py
- Last refreshed 2026-07-15 via curl; efficient added after original four-tier lineup

## Concepts
- Kilo Gateway
- auto-routing models
- provider catalog
- Hermes integration
- model pricing tiers

## Files
- `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-gateway-models.md`

_Importance: 4 · Confidence: 1_
