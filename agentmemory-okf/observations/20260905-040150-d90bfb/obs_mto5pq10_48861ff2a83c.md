---
type: FileRead
title: Read system_prompt.py
description: Inspecting the system prompt assembly logic
resource: agentmemory://observation/obs_mto5pq10_48861ff2a83c
tags: ["system prompt assembly", "prefix caching", "tiered prompt construction", "model gating", "fileread"]
timestamp: 2026-09-05T09:04:44.289192+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 7
confidence: 1
---
# Summary

The user is examining how the AI agent's system prompt is constructed. This file defines the tiered assembly process designed to maintain prefix cache warmth while incorporating dynamic context.

## Facts
- The system prompt is built using three tiers: stable, context, and volatile.
- Stable tier contains identity, guidance, env hints, and coding brief.
- Context tier contains workspace snapshot and caller system message.
- Volatile tier contains skills index, memory, USER.md, and timestamp.
- Includes logic for model gating (_model_gate) and platform hint overrides (_resolve_platform_hint).

## Concepts
- system prompt assembly
- prefix caching
- tiered prompt construction
- model gating

## Files
- `/Users/davec/.hermes/hermes-agent/agent/system_prompt.py`

_Importance: 7 · Confidence: 1_
