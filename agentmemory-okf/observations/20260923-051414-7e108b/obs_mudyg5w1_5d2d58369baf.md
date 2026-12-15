---
type: FileRead
title: Read Kilo Gateway Model Catalog
description: Reviewing available auto-routing models and authentication requirements
resource: agentmemory://observation/obs_mudyg5w1_5d2d58369baf
tags: ["auto-routing models", "API authentication", "model provider integration", "kilo-gateway", "fileread"]
timestamp: 2026-09-23T10:23:21.551808+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

The user retrieved the Kilo Gateway model catalog to understand tier capabilities, pricing, and authentication constraints. This information is critical for configuring the Hermes agent and selecting appropriate models for different task requirements.

## Facts
- Kilo Gateway offers auto-routing tiers: frontier, balanced, efficient, small, and free.
- `kilo-auto/frontier` and `kilo-auto/balanced` require a paid account (401 error if missing).
- `kilo-auto/efficient` and `kilo-auto/small` work with standard `KILOCODE_API_KEY`.
- Hermes integration requires `provider: kilocode` and `base_url: https://api.kilo.ai/api/gateway` in `config.yaml`.
- The correct environment variable for Hermes is `KILOCODE_API_KEY`, not `KILO_API_KEY`.

## Concepts
- auto-routing models
- API authentication
- model provider integration
- kilo-gateway

## Files
- `references/kilo-gateway-models.md`

_Importance: 5 · Confidence: 1_
