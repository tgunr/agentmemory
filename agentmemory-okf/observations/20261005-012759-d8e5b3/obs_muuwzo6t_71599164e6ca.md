---
type: CommandRun
title: Live model routing and optimization test with hermes MOA list
description: Terminal executed router.py, optimize.py, and hermes moa list
resource: agentmemory://observation/obs_muuwzo6t_71599164e6ca
tags: ["model routing", "provider selection", "Mixture of Agents", "kilocode provider", "hermes CLI", "commandrun"]
timestamp: 2026-10-05T07:14:37.488661+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

The agent ran a diagnostic chain testing autonomous model selection routing and optimization scripts against sample prompts, then listed hermes MOA presets. Both router and optimize selected kilocode provider with kilo-auto/efficient model, while hermes MOA showed kilocode aggregator carrying almost all cost in the free-mix preset. The command was security-flagged as HIGH but auto-approved.

## Facts
- Ran ~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py with prompt "audit the cron jobs for provider drift"
- Router output: TASK_TYPE general, TARGET_TIER 1, PROVIDER kilocode, MODEL kilo-auto/efficient, REASON priority-list pick for general tier 2 scored 0.0 vs best 8.0, COST_SIGNAL low, OLLAMA_AVAILABLE 100
- Ran ~/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py with prompt "fix the broken cron provider pin" using venv python at ~/.hermes/hermes-agent/.venv/bin/python3
- Optimize output: task_type code, tier 2, provider kilocode, model kilo-auto/efficient, cost low, reason picked by score lower better tier=2 vram=NoneGB task=code target_tier=2
- Ran hermes moa list showing Mixture of Agents presets, default free-mix, active off, three models listed, aggregator kilocode:kilo-auto/efficient acting model carrying almost all cost
- Command exit code 0; security scan flagged HIGH for nested executable body but auto-approved by smart approval

## Concepts
- model routing
- provider selection
- Mixture of Agents
- kilocode provider
- hermes CLI

## Files
- `~/sources/hermes-knowledge/skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 5 · Confidence: 1_
