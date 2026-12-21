---
type: Search
title: Research Hermes Agent auxiliary model configuration
description: Web search on Hermes Agent docs for auxiliary LLM side-jobs and config behavior
resource: agentmemory://observation/obs_mufm635e_f56ce75ff0f8
tags: ["Hermes Agent", "auxiliary models", "context compression", "vision model", "session_search", "config.yaml", "gateway hot reload", "search"]
timestamp: 2026-09-24T14:15:08.395766+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 3
confidence: 1
---
# Summary

A web search was run to understand how Hermes Agent configures auxiliary models for tasks like compression, vision, and session search. The results show that these side-jobs can use the main model by default or be overridden per task, and that some config.yaml compression and context changes are hot-applied by the running gateway.

## Facts
- Hermes Agent auxiliary models are smaller side-jobs offloaded from the main agent: context compression, vision/image analysis, web-page summarization, approval scoring, MCP tool routing, session-title generation, and skill search.
- By default, auxiliary tasks such as vision, approval classification, compression, and session titles route to the main chat model unless overridden.
- Per-task override example: auxiliary.compression.provider: openrouter with model: google/gemini-2.5-flash for cheaper compression.
- Editing model.context_length or any compression.* key in config.yaml on a running gateway applies on the next message without gateway restart, /reset, or session rotation; the cached-agent signature includes these keys and transparently rebuilds the agent.
- API keys and tool/skill config still require the usual reload paths.
- A suggested budget setup uses a premium main model with cheap auxiliary roles: compression as a cheap but competent summarizer, session_search as a cheap fast summarizer, approval as a cheap classifier, skills_hub as a cheap fast model, and flush_memories as a cheap structured extractor; set vision independently if needed.
- Primary source is the Hermes Agent docs page Configuring Models at https://hermes-agent.nousresearch.com/docs/user-guide/configuring-models, with mirrored docs and a practitioner guide also returned.

## Concepts
- Hermes Agent
- auxiliary models
- context compression
- vision model
- session_search
- config.yaml
- gateway hot reload

_Importance: 3 · Confidence: 1_
