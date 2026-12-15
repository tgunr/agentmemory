---
type: discovery
title: Inspect Hermes Agent Logs
description: Analyzing system startup and plugin registration
resource: agentmemory://observation/obs_muo0t5if_2671bd363c79
tags: ["plugin registration", "multi-profile hosting", "provider abstraction", "hermes_cli", "discovery"]
timestamp: 2026-09-30T11:27:08.580409+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

The agent inspected the hermes_cli logs to understand the environment configuration. The logs reveal the successful registration of various web, image, and video generation providers, as well as the initialization of the multi-profile hosting system.

## Facts
- Hermes CLI discovered 62 plugins, with 38 enabled.
- Registered providers include: browser-use, deepinfra, fal, meta-ai, openrouter, brave-free, ddgs, exa, firecrawl, keenable, openai-native, parallel, perplexity, searxng, tavily, xai, and wsp (web-search-plus).
- Multi-profile hosting is active with 10 profiles: default, ai, cc, designer, develop, ollama, personal, ranch, shop, and systems.
- Plugin API routes are mounted for memory-wiki, hermes-achievements, and kanban.

## Concepts
- plugin registration
- multi-profile hosting
- provider abstraction
- hermes_cli

## Files
- `~/.hermes/logs/agent.log`

_Importance: 3 · Confidence: 1_
