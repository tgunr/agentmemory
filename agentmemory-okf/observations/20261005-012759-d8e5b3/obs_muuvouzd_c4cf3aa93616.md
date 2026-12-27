---
type: FileRead
title: Read model-selection-routing skill documentation
description: Skill documentation for cheaper provider and model selection per prompt
resource: agentmemory://observation/obs_muuvouzd_c4cf3aa93616
tags: ["model selection routing", "prompt-time routing", "Ollama API availability checking", "YAML model registry", "Kilo auto-tier routing", "OpenCode getSmallModel pattern", "cost optimization", "recent-model scoring", "fileread"]
timestamp: 2026-10-05T06:38:13.459214+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 2
confidence: 1
---
# Summary

The read exposed a Hermes skill for prompt-time model routing across Kilo, Nous, and Ollama. It describes a registry plus live Ollama availability and metadata overlay, per-task priority lists, recent-model scoring, and fallback behavior. The output was truncated, so later sections were not visible.

## Facts
- The skill is named model-selection-routing, version 1.3.0, authored by Hermes Agent under MIT license.
- Its description says it performs prompt-time model routing for Kilo, Nous, and Ollama to choose the cheapest viable provider or model per request instead of manually overriding from the model popup.
- It distinguishes prompt-time routing from Hermes built-in failover configuration such as model.provider, model.default, fallback_providers, cron overrides, and provider fallback in session creation.
- The design is modeled on Kilo auto-tier routing in packages/kilo-gateway/src/api/models.ts and OpenCode packages/opencode/src/provider/provider.ts::getSmallModel.
- Routing uses an externalized models.yaml registry that can be edited to change routing without script edits.
- At call time it checks installed models through the Ollama /api/tags endpoint and filters the registry to models that are actually present; models not installed are marked live false and skipped.
- Ollama response metadata including parameter_size, context_length, and capabilities is overlaid on registry hints, while registry tier, good_for, and quality_bonus remain the routing source of truth.
- For each provider and task_type there is a priority list; the first available model is the default pick, with scoring able to override if the priority pick is not within a small margin of the best score.
- state/recent.json records recent picks and gives recent models a small score bonus for session stickiness.
- At or below target tier 2, local Ollama models receive a strong negative score, and hosted models receive a strong positive score at target tier 1; if Ollama is unreachable the router skips the live overlay, uses the registry as-is, marks Ollama models as not live, and supports --no-api to force that behavior.
- Prompt classification produces a task_type in code, research, cheap, or general via keyword patterns, a difficulty from 0 to 3 via hard or trivial patterns and word count, and a target_tier from a task_type and difficulty table with default tier 1 for cheap or trivial work.
- The tool output was truncated during the read, so content after line 79 was not visible.

## Concepts
- model selection routing
- prompt-time routing
- Ollama API availability checking
- YAML model registry
- Kilo auto-tier routing
- OpenCode getSmallModel pattern
- cost optimization
- recent-model scoring
- graceful provider fallback

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/model-selection-routing/SKILL.md`

_Importance: 2 · Confidence: 1_
