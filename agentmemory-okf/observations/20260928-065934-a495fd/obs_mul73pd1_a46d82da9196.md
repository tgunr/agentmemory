---
type: Search
title: Web search: Kilo Code, Jev model, and router announcements
description: Search for "kilo code Jev model router announcement"
resource: agentmemory://observation/obs_mul73pd1_a46d82da9196
tags: ["model routing", "Kilo Code", "Jev", "TypeSafe AI", "System One Models", "ModelRouterMiddleware", "LangChain", "AI coding agent", "search"]
timestamp: 2026-09-28T12:00:00.033532+00:00
source: agentmemory
session_id: 20260928_065934_a495fd
importance: 3
confidence: 1
---
# Summary

The search gathered information about TypeSafe AI's Jev model and Kilo Code's model routing features. Jev is TypeSafe AI's first public System One model, shown being used both for structured binary/score classification and as a routing model in LangChain's ModelRouterMiddleware. Kilo Code, now acquired by Anaconda, is an open source, model-agnostic coding agent that supports model routing for cost optimization. Note the perplexity backend failure and fallback to the firecrawl keyless tier.

## Facts
- TypeSafe AI announced "System One Models & Jev"; Jev is its first public model, available in early access (model id "jev-latest").
- Kilo Code is an open source AI coding agent for VS Code, JetBrains, CLI, and Cloud, offering 500+ models and bring-your-own-keys at zero markup.
- Kilo has been acquired by Anaconda; announcement states 3M+ developers use Kilo Code.
- LangChain published "Building a Harness with Jev" describing Jev use cases including model routing via ModelRouterMiddleware with ModelChoice definitions (fast vs. powerful models based on criteria).
- Jev exposes a structured question-answering API: questions with a "type" (e.g., "noul") and instructions, returning a numeric score (e.g., 0.999).
- Kilo offers model routing to optimize AI coding costs, with flexible provider options and cost visibility.
- Search backend 'perplexity' failed (Nous Tool Gateway not available/entitled); result was rescued from keyless free tier served by firecrawl. Next call will retry perplexity.

## Concepts
- model routing
- Kilo Code
- Jev
- TypeSafe AI
- System One Models
- ModelRouterMiddleware
- LangChain
- AI coding agent
- web search fallback

_Importance: 3 · Confidence: 1_
