---
type: CommandRun
title: Fetched OpenRouter Auto Router documentation
description: curl downloaded /tmp/or_auto.md (17,272 bytes) describing auto model routing
resource: agentmemory://observation/obs_mudyb71m_4993d178b8e9
tags: ["OpenRouter Auto Router", "模型路由 / model routing", "cost tier settings", "market share-based model selection", "commandrun"]
timestamp: 2026-09-23T10:19:29.764975+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 5
confidence: 1
---
# Summary

Fetched the OpenRouter Auto Router guide via curl to /tmp/or_auto.md. The documentation explains how the router automatically selects models based on aggregate community spend over a trailing 7-day window, supports cost tiers and per-slug plugin IDs, and degrades gracefully when routing signals are unavailable.

## Facts
- Documentation saved to /tmp/or_auto.md, 17,272 bytes total
- Two router slugs: openrouter/auto and openrouter/auto-beta
- Auto-beta uses plugin id auto-beta-router; auto uses auto-router
- Settings under wrong plugin id are silently ignored
- Cost tiers: low, medium, high, xhigh, max
- Router classifies prompts into ~30 fine-grained task types, ranks by 7-day market spend share, then routes with fallbacks
- Router degrades gracefully to a default model set if classification or rankings are unavailable

## Concepts
- OpenRouter Auto Router
- 模型路由 / model routing
- cost tier settings
- market share-based model selection

## Files
- `/tmp/or_auto.md`

_Importance: 5 · Confidence: 1_
