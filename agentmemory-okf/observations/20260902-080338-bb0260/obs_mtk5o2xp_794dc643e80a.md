---
type: FileRead
title: Read Hermes configuration file
description: Inspecting orchestrator and MOA (Mixture of Agents) settings
resource: agentmemory://observation/obs_mtk5o2xp_794dc643e80a
tags: ["Mixture of Agents (MOA)", "LLM orchestration", "model presets", "agent configuration", "fileread"]
timestamp: 2026-09-02T13:52:23.002194+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 5
confidence: 1
---
# Summary

The user read a portion of the Hermes configuration file to understand the orchestration settings and the Mixture of Agents (MOA) model presets. This reveals the specific LLM providers and aggregation strategies currently in use.

## Facts
- orchestrator_enabled is set to true
- subagent_auto_approve is false
- MOA default_preset is 'free-mix'
- MOA 'free-mix' preset uses various providers: nous, kilocode, xai, openrouter, llamacpp
- MOA 'free-mix' aggregator model is poolside/laguna-s-2.1:free
- skills include external_dirs pointing to ~/sources/hermes-knowledge/skills

## Concepts
- Mixture of Agents (MOA)
- LLM orchestration
- model presets
- agent configuration

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
