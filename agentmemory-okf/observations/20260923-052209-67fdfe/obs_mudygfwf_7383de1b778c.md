---
type: WebFetch
title: Jev article fetched via r.jina.ai reader proxy
description: Medium article on TypeSafe AI's Jev, a structured-decision alternative to LLMs
resource: agentmemory://observation/obs_mudygfwf_7383de1b778c
tags: ["Jev model", "TypeSafe AI", "LLM latency and cost", "structured decision-making", "r.jina.ai reader proxy", "Medium article extraction", "webfetch"]
timestamp: 2026-09-23T10:23:34.523850+00:00
source: agentmemory
session_id: 20260923_052209_67fdfe
importance: 4
confidence: 1
---
# Summary

A browser_exec call loaded the Medium article through the r.jina.ai reader proxy and returned its title plus introductory text. The content introduces Jev from TypeSafe AI as an early-access structured-decision model positioned to address LLM latency and cost limits. The extraction was partial, ending at "for code to act…".

## Facts
- browser_exec successfully loaded the Medium article through https://r.jina.ai/https://medium.com/tailed-tech/jev-makes-llms-look-slow-and-expensive-35b5704348ef and returned page title "Jev Makes LLMs Look Slow and Expensive".
- The article metadata shows Published Time 2026-09-16T21:12:39Z, a 5 min read, and "6 days ago".
- The page includes a byline image/link for Jacob Ferus at Medium @dreamferus.
- The article states TypeSafe AI has introduced Jev, available in early access; unlike an LLM, Jev does not generate free-form text and returns structured decisions such as choices, scores, and probabilities for code to act.
- Diogo Almeida was a researcher at OpenAI who worked on instruction-following methods that enabled ChatGPT; he left OpenAI in 2024 and spent roughly two years in stealth mode before returning with TypeSafe AI.
- The article frames LLMs as slow and expensive, describing a tradeoff between small models with lower intelligence and frontier models with capability but latency and cost; it cites robots and live data streams as workloads that cannot tolerate per-decision delays or sending every event through an expensive reasoning model.
- The extracted body text length was 1795 characters, and the printed content ended at "for code to act…", indicating partial extraction.

## Concepts
- Jev model
- TypeSafe AI
- LLM latency and cost
- structured decision-making
- r.jina.ai reader proxy
- Medium article extraction

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20260923_052209_67fdfe`

_Importance: 4 · Confidence: 1_
