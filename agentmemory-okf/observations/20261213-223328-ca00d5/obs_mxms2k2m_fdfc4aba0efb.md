---
type: Search
title: Search Hermes configuration for subq and kilocode
description: Examining model and provider settings in ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mxms2k2m_fdfc4aba0efb
tags: ["LLM configuration", "provider routing", "agent architecture", "subquadratic", "kilocode", "search"]
timestamp: 2026-12-14T04:33:51.646407+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 5
confidence: 1
---
# Summary

The user searched the Hermes configuration file to understand how 'subq' and 'kilocode' are configured. The results show that 'subq-savant-1.4' is a primary model used across many different agent roles, often routed through the 'kilocode' provider.

## Facts
- Multiple agents (curator, kanban_decomposer, mcp, profile_describer, review, triage_specifier, vision) use 'subquadratic/subq-savant-1.4' via 'kilocode' provider.
- The 'subq' specific configuration block defines an API at 'https://api.subq.ai/v1'.
- The 'kilocode' provider is used extensively across various specialized tasks (compression, session_search, skills_hub, etc.).

## Concepts
- LLM configuration
- provider routing
- agent architecture
- subquadratic
- kilocode

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
