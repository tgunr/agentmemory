---
type: FileRead
title: Viewed model guard context in optimize.py
description: Lines 345-375 of optimize.py around model_actionable check
resource: agentmemory://observation/obs_muqo3w5w_ba0b7532bc9a
tags: ["model guard", "configured providers", "route actionable check", "fileread"]
timestamp: 2026-10-02T07:54:53.202280+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

Inspected the model guard section of optimize.py to understand how classification and routing results determine whether a model switch is actionable. The code computes model_actionable by validating the route's provider/model against configured providers, then persists the suggestion and either applies it or falls into a dry-run/interactive path.

## Facts
- File path: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py
- Lines shown: 345-375
- Calls run_classify(prompt) and run_route(prompt)
- model_actionable is True only if route has provider and model, and route provider is in _configured_providers()
- servers derived from cls.get("servers") unless args.enable overrides
- print_suggestion called with label, confidence, servers, route, model_actionable
- _save persists prompt, label, confidence, servers, route, model_actionable
- If args.apply or args.yes, returns apply(...); otherwise interactive or dry-run branch

## Concepts
- model guard
- configured providers
- route actionable check

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
