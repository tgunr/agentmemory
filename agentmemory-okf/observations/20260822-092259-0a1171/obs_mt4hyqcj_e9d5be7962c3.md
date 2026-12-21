---
type: discovery
title: Explored Hermes skills directory and read skill manifests
description: Listed skills path, model-selection-routing SKILL.md, and parked-mode skill
resource: agentmemory://observation/obs_mt4hyqcj_e9d5be7962c3
tags: ["model selection routing", "skill system", "parked mode", "Hermes agent", "discovery"]
timestamp: 2026-08-22T14:52:16.480416+00:00
source: agentmemory
session_id: 20260822_092259_0a1171
importance: 5
confidence: 1
---
# Summary

Explored the Hermes skills directory to understand available skills. Read the model-selection-routing SKILL.md which describes prompt-time model/provider routing separate from config-level failover, and discovered a parked-mode skill for handling instruction-less turns. This establishes the skill system structure and conventions used by the Hermes agent.

## Facts
- Skills directory is /Users/davec/.hermes/skills
- model-selection-routing skill version 1.3.0, author Hermes Agent, license MIT
- model-selection-routing provides prompt-time model routing for Kilo, Nous, and Ollama providers
- It is distinct from built-in failover: model.provider/model.default, fallback_providers, cron overrides, session creation fallback
- parked-mode skill exists for turns with no real instruction (scaffolding-only turns)
- parked-mode behavior: detect instruction, emit one minimal honest acknowledgment, do not fabricate tasks or echo wrappers

## Concepts
- model selection routing
- skill system
- parked mode
- Hermes agent

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`
- `/Users/davec/.hermes/skills`

_Importance: 5 · Confidence: 1_
