---
type: FileRead
title: Read Hermes Agent Development Guide
description: Exploring core architectural principles and contribution guidelines
resource: agentmemory://observation/obs_mtk2679f_7e4ec0e1f7bf
tags: ["prompt caching", "narrow waist architecture", "plugin-based extension", "context compression", "fileread"]
timestamp: 2026-09-02T12:14:29.950077+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 7
confidence: 1
---
# Summary

The agent read the AGENTS.md guide to understand the architectural constraints of the Hermes codebase. This establishes the "narrow waist" design pattern and the critical importance of maintaining prompt caching efficiency.

## Facts
- Hermes design priority: Per-conversation prompt caching is sacred; avoid mutating past context or swapping toolsets mid-conversation.
- The core agent is a "narrow waist"; new capabilities should be added via plugins, skills, or CLI commands rather than core model tools.
- Core tools are expensive because they are sent on every API call, so the bar for adding core tools is high.
- The project encourages aggressive product expansion at the edges (platforms, channels, providers) but conservation at the core.
- Refactoring "god-files" (e.g., cli.py, run_agent.py) into clean modules is a desired contribution type.

## Concepts
- prompt caching
- narrow waist architecture
- plugin-based extension
- context compression

## Files
- `/Users/davec/.hermes/hermes-agent/AGENTS.md`

_Importance: 7 · Confidence: 1_
