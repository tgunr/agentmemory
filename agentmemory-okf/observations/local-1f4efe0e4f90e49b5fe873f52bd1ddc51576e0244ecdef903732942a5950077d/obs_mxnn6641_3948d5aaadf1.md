---
type: CommandRun
title: Query model usage from state database
description: Analyzing session_model_usage for Kilo AI billing providers
resource: agentmemory://observation/obs_mxnn6641_3948d5aaadf1
tags: ["SQL query", "SQLite", "billing provider", "token usage tracking", "model orchestration", "commandrun"]
timestamp: 2026-12-14T19:04:28.273999+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 3
confidence: 1
---
# Summary

The user executed a Python script via terminal to query an SQLite database tracking model usage. This was done to inspect billing configurations and token usage for models routed through the kilo.ai gateway.

## Facts
- Query targeted models with 'kilo' in their billing_base_url
- Primary models found: 'subquadratic/subq-savant-1.4', 'kilo-auto/free', and 'kilo-auto/frontier'
- Billing providers include 'custom', 'kilocode', and 'kilo'
- Database used: ~/.hermes/state.db

## Concepts
- SQL query
- SQLite
- billing provider
- token usage tracking
- model orchestration

## Files
- `~/.hermes/state.db`

_Importance: 3 · Confidence: 1_
