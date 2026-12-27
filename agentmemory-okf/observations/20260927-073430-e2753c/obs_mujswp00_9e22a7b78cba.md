---
type: discovery
title: Hermes auxiliary model configuration search
description: Session search surfaced prior Hermes auxiliary model roles and config commands.
resource: agentmemory://observation/obs_mujswp00_9e22a7b78cba
tags: ["Hermes auxiliary models", "Hermes config", "context compression", "session search", "model routing", "MCP tool routing", "vision model routing", "discovery"]
timestamp: 2026-09-27T12:34:52.174884+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 6
confidence: 1
---
# Summary

A session search for "auxiliary model" surfaced a prior Hermes configuration discussion and related commands. The answer described auxiliary model roles and recommended cheap auxiliary models plus a separate vision model. The result also showed compression configured against a local Apple FM endpoint and session search/title generation routed to kilocode.

## Facts
- Query was "auxiliary model"; the search succeeded in discover mode and returned one relevant session, 20260924_091419_9cba88, titled "Show all commands", source desktop, model kilo-auto/free, dated September 24, 2026 at 09:14 AM.
- The prior assistant answer explained that Hermes auxiliary model calls handle context compression, vision/image analysis, web-page summarization/extraction, approval scoring/classification, MCP tool routing, session-title generation, skill search/skills hub, and memory flushing/compaction.
- Auxiliary jobs run automatically from the agent/runtime during long sessions, image uploads, tool selection, and memory maintenance; without configuration Hermes uses the main provider/model, which can be more expensive for repetitive side jobs.
- Recommended budget pattern: use a strong main chat model and cheap/fast models for compression, session search, approval, skill search, title generation, and memory flush, with a separate vision-capable model for vision tasks.
- Commands shown set auxiliary.compression.provider to apple-fm, auxiliary.compression.model to system, auxiliary.compression.base_url to http://localhost:8001/v1, auxiliary.compression.context_length to 128000, and auxiliary.compression.timeout to 120.
- The same result showed auxiliary.session_search.provider set to kilocode and auxiliary.title_generation.provider set to kilocode; some model values were truncated in the snippet.

## Concepts
- Hermes auxiliary models
- Hermes config
- context compression
- session search
- model routing
- MCP tool routing
- vision model routing

_Importance: 6 · Confidence: 1_
