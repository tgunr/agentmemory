---
type: discovery
title: Skill Discovery: model-selection-routing
description: Details of the prompt-time model routing skill
resource: agentmemory://observation/obs_mvp8nsml_23125ef8ea09
tags: ["prompt-time model routing", "model provider selection", "Ollama API integration", "task classification", "cost optimization", "model tiering", "discovery"]
timestamp: 2026-10-26T12:34:24.034116+00:00
source: agentmemory
session_id: local-62f7e4da81c7f51bea7914b959f8cd75566c6624dcb518a00dab360e6e04e58e
importance: 6
confidence: 1
---
# Summary

The agent inspected the 'model-selection-routing' skill to understand how Hermes manages model selection at runtime. This skill automates choosing models based on task difficulty and provider availability, distinguishing itself from static configuration-level failover.

## Facts
- The skill provides prompt-time routing for Kilo, Nous, and Ollama to select the cheapest viable provider/model.
- It implements an externalized registry via models.yaml, mimicking Kilo's architecture.
- It performs a live availability check using Ollama's /api/tags endpoint.
- Routing logic uses task classification (code, research, cheap, general), difficulty scoring, and a priority list.
- It includes "Recent-model memory" via state/recent.json to reward session stickiness.
- Features a "Local-first bias" for low target tiers to prevent cost blowouts on trivial work.

## Concepts
- prompt-time model routing
- model provider selection
- Ollama API integration
- task classification
- cost optimization
- model tiering

## Files
- `models.yaml`
- `state/recent.json`

_Importance: 6 · Confidence: 1_
