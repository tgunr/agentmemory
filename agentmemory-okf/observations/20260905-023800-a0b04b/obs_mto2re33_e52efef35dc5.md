---
type: Search
title: OpenRouter Auto Router (Beta) model explanation
description: web_search for "openrouter auto-beta model what is it"
resource: agentmemory://observation/obs_mto2re33_e52efef35dc5
tags: ["Auto Router (Beta)", "openrouter/auto-beta", "task-aware model routing", "cost-quality tradeoff", "share of spend", "search"]
timestamp: 2026-09-05T07:42:03.275201+00:00
source: agentmemory
session_id: 20260905_023800_a0b04b
importance: 5
confidence: 1
---
# Summary

Web search returned documentation explaining that `openrouter/auto-beta` is OpenRouter's task-aware model router. It classifies prompts by task type, ranks models by real-world community spend share, applies a cost/quality dial, and routes with fallbacks, billing at the routed model's rate. This replaces the deprecated NotDiamond-powered `openrouter/auto`.

## Facts
- Auto Router (Beta) is a task-aware router from OpenRouter accessed via model slug `openrouter/auto-beta`
- It classifies each request into ~30 fine-grained task types (e.g., code:debugging, agent:multi_step_planning, math, research_report)
- Routes to the most popular model for that task based on aggregate spend over a trailing 7-day window ("Share of Spend")
- Applies a user-selectable cost/quality tradeoff via the `cost_quality_tradeoff` setting to filter candidates
- Priced at the same rate as the routed model; the actual model used is in the response `model` attribute
- Auto (`openrouter/auto`, powered by NotDiamond) is deprecated and being replaced by Auto Beta

## Concepts
- Auto Router (Beta)
- openrouter/auto-beta
- task-aware model routing
- cost-quality tradeoff
- share of spend

_Importance: 5 · Confidence: 1_
