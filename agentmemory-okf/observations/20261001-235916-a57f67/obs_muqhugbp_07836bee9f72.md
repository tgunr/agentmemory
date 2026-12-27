---
type: CommandRun
title: Hermes insights report for last 3 days
description: Diagnostics run via `hermes insights --days 3`, covering Sep 29–Oct 01, 2026
resource: agentmemory://observation/obs_muqhugbp_07836bee9f72
tags: ["Hermes insights", "token usage analytics", "model usage breakdown", "platform session statistics", "commandrun"]
timestamp: 2026-10-02T04:59:35.075067+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 2
confidence: 1
---
# Summary

The user ran a Hermes insights diagnostic for the past three days, producing aggregated session, token, model, and platform usage statistics. The output was piped through `head -50`, truncating the top-tools breakdown. This provides a baseline view of activity volume and model/platform mix but no pricing or tool-level detail.

## Facts
- Report period: Sep 29, 2026 — Oct 01, 2026
- 113 sessions, 3,936 messages, 1,778 tool calls, 486 user messages
- Token usage: 28,919,702 input, 4,323,665 output, 195,993,935 total; active time ~17.0d; avg session ~4h 34m; avg 34.8 msgs/session
- Cost: 102 sessions had no pricing data
- Top models by sessions/tokens: efficient (28 sessions, 130.5M tokens), free (11, 43.9M), step-3.7-flash:free (3, 12.8M), glm-5.3-flash (12, 3.3M), frontier (8, 1.3M), default (1, 1.3M), qwen3:0.6b-128k (13, 1.2M), free-mix (6, 1.0M), system (14, 219K), space-bunny-alpha (30, 174K), laguna-s-2.1:free (3, 111K), step-3.7-flash (3, 35K), qwen3:4b-128k (1, 28K)
- Platforms: kanban 41 sessions/679 msgs/43.3M tokens, cron 35/229/2.2M, desktop 24/2,282/119.0M, tui 7/716/23.0M, oneshot 6/30/407K
- Top tools section was truncated by `head -50`, so tool call counts were not captured

## Concepts
- Hermes insights
- token usage analytics
- model usage breakdown
- platform session statistics

_Importance: 2 · Confidence: 1_
