---
type: discovery
title: Inspect Hermes configuration
description: Searching ~/.hermes/config.yaml for model routing and feature flags
resource: agentmemory://observation/obs_mtk5nq6h_e0c977a98a02
tags: ["Mixture of Agents (MOA)", "model routing", "feature flags", "config.yaml", "free-mix", "discovery"]
timestamp: 2026-09-02T13:52:06.470362+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

The user ran a Python script to grep the Hermes configuration file for key model routing and enablement settings. This reveals the active model mix, the MOA (Mixture of Agents) architecture settings, and the status of various system features.

## Facts
- Configuration file located at ~/.hermes/config.yaml
- Contains 'moa' (Mixture of Agents) configuration with 'free-mix' and 'all-free-cloud' strategies
- Uses specific free models: kilo-auto/free, tencent/hy3:free, and stepfun/step-3.7-flash:free
- Includes various feature toggles like 'orchestrator_enabled', 'tirith_enabled', and 'repo_scan_enabled'
- Aggregator and reference_max_tokens (600) are defined for MOA strategies

## Concepts
- Mixture of Agents (MOA)
- model routing
- feature flags
- config.yaml
- free-mix

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
