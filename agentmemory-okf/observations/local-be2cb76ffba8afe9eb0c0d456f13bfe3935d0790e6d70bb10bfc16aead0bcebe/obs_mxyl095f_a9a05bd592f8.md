---
type: CommandRun
title: Kilocode provider configuration discovered in Hermes config
description: Searched /home/davec/.hermes config files for kilocode references
resource: agentmemory://observation/obs_mxyl095f_a9a05bd592f8
tags: ["LLM provider configuration", "kilocode / Kilo Code", "environment variables", "YAML configuration", "commandrun"]
timestamp: 2026-12-22T10:49:20.979610+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 4
confidence: 1
---
# Summary

A terminal grep command inspected Hermes configuration files to discover how the kilocode (Kilo Code) provider is configured. The search revealed multiple components use the kilocode provider with various models and timeouts, the default profile defines the kilocode provider with an API gateway URL and API key from environment variables, and two relevant env vars (KILO_API_KEY, KILOCODE_API_KEY) exist.

## Facts
- Command ran in /home/davec/.hermes with exit code 0
- config.yaml lines 42-77 show kilocode provider used by compression, curator, kanban_decomposer, mcp, profile_describer, review, session_search, and skills_hub components
- Models referenced include subquadratic/subq-savant-1.4 and kilo-auto/free, kilo-auto/efficient, kilo-auto/small
- profiles/default/config.yaml line 321 defines kilocode provider with api: https://api.kilo.ai/api/gateway, api_key: ${KILOCODE_API_KEY}, default_model: kilo-auto/free, discover_models: false
- kilo-auto/free has context_length 256000; kilo-auto/efficient and kilo-auto/balanced have context_length 1000000
- Environment variables found: KILO_API_KEY and KILOCODE_API_KEY
- monitor component uses provider: auto with empty api_key, base_url, and model

## Concepts
- LLM provider configuration
- kilocode / Kilo Code
- environment variables
- YAML configuration

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/profiles/default/config.yaml`
- `/home/davec/.hermes/.env`
- `/home/davec/.hermes/profiles/default/.env`

_Importance: 4 · Confidence: 1_
