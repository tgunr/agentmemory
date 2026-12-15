---
type: Search
title: Search for auto-selection and model patterns in documentation
description: Scanning .hermes skills directory for model configuration patterns
resource: agentmemory://observation/obs_mto2ml1f_4db756f3cc33
tags: ["model provider failover", "LLM error debugging", "API gateway authentication", "kilo-auto", "autoreason", "search"]
timestamp: 2026-09-05T07:38:19.008064+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 5
confidence: 1
---
# Summary

Performed a glob search for "auto.*select", "auto.*model", etc., across all markdown files in the .hermes directory. Found critical information regarding Kilo model tiers, debugging LLM errors, and Hermes fallback provider logic.

## Facts
- Kilo models include kilo-auto/free, kilo-auto/small, kilo-auto/balanced, and kilo-auto/frontier.
- Kilo API uses gateway URL: https://api.kilo.ai/api/gateway/v1/chat/completions.
- KILOCODE_API_KEY is the required environment variable for Kilo provider.
- Hermes supports mid-session fallback providers for rate limits, 5xx, or auth errors.
- erre_0/PAID_MODEL_AUTH_REQUIRED indicates valid API key but insufficient credits/auth for specific models.

## Concepts
- model provider failover
- LLM error debugging
- API gateway authentication
- kilo-auto
- autoreason

## Files
- `/Users/davec/.hermes/skills/apple/bettertouchtool/SKILL.md`
- `/Users/davec/.hermes/skills/mcp/mcp-troubleshooting/SKILL.md`
- `/Users/davec/.hermes/skills/research/distributed-inference/SKILL.md`
- `/Users/davec/.hermes/skills/configuration/hermes-fallback-providers/SKILL.md`
- `/Users/davec/.hermes/skills/research/research-tools/references/research-paper-writing.md`

_Importance: 5 · Confidence: 1_
