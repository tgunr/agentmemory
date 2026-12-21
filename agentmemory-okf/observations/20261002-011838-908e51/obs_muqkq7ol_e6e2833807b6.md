---
type: CommandRun
title: Read Hermes agent kanban and auxiliary LLM configuration
description: Extracted kanban settings and triage/decomposer LLM configs from config.yaml
resource: agentmemory://observation/obs_muqkq7ol_e6e2833807b6
tags: ["YAML configuration parsing", "Hermes agent kanban settings", "auxiliary LLM provider configuration", "commandrun"]
timestamp: 2026-10-02T06:20:16.099105+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 3
confidence: 1
---
# Summary

A terminal command parsed the Hermes agent YAML configuration and printed the kanban section plus auxiliary triage_specifier and kanban_decomposer blocks. The kanban settings enable automatic task decomposition with a limit of one in-progress item and a 60-second dispatch interval. Both auxiliary LLM configs point to the kilocode provider with kilo-auto/free model but have empty API keys and base URLs, which may indicate incomplete credential setup.

## Facts
- Kanban config: auto_decompose=True, auto_decompose_per_tick=3, max_in_progress=1, dispatch_in_gateway=True, dispatch_interval_seconds=60, failure_limit=1
- Auxiliary triage_specifier: provider kilocode, model kilo-auto/free, timeout 120s, empty api_key and base_url
- Auxiliary kanban_decomposer: provider kilocode, model kilo-auto/free, timeout 60s, empty api_key and base_url
- Config parsed from /Users/davec/.hermes/config.yaml using Python yaml.safe_load

## Concepts
- YAML configuration parsing
- Hermes agent kanban settings
- auxiliary LLM provider configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
