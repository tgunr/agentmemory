---
type: Search
title: Kilo Auto Model tier gateway search results
description: web_search for kilo kilocode auto-beta model tier gateway
resource: agentmemory://observation/obs_mudy9ali_8627ef5bfa48
tags: ["Kilo Gateway", "Auto Model tiers", "model routing", "x-kilocode-mode header", "kilo-auto/* tier IDs", "search"]
timestamp: 2026-09-23T10:18:01.058767+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 4
confidence: 1
---
# Summary

Web search returned Kilo documentation confirming that Kilo Gateway handles Auto Model tier routing with stable kilo-auto/* tier IDs and the x-kilocode-mode header for Frontier. The gateway consists of cloud API routes and a client package in the kilocode repository. This establishes how Auto Model tiers route requests without manual configuration.

## Facts
- Search query: "kilo" OR "kilocode" "auto-beta" model tier gateway
- Kilo Gateway provides 500+ hosted-model catalog and routing infrastructure behind Auto Model tiers
- Auto virtual models select underlying models using tier-specific routing; Frontier uses x-kilocode-mode request header
- Example Auto Model tier ID: kilo-auto/frontier; clients send stable kilo-auto/* tier IDs
- Gateway architecture: cloud API routes plus packages/kilo-gateway client integration in Kilo-Org/kilocode
- Relevant docs: kilo.ai/docs/gateway/models-and-providers, kilo.ai/docs/code-with-ai/agents/auto-model, kilo.ai/docs/contributing/architecture/auto-model-tiers
- GitHub source: Kilo-Org/kilocode packages/kilo-docs/pages/code-with-ai/agents/auto-model.md

## Concepts
- Kilo Gateway
- Auto Model tiers
- model routing
- x-kilocode-mode header
- kilo-auto/* tier IDs

## Files
- `https://kilo.ai/docs/gateway/models-and-providers`
- `https://kilo.ai/docs/code-with-ai/agents/auto-model`
- `https://kilo.ai/docs/contributing/architecture/auto-model-tiers`
- `https://github.com/Kilo-Org/kilocode/blob/main/packages/kilo-docs/pages/code-with-ai/agents/auto-model.md`

_Importance: 4 · Confidence: 1_
