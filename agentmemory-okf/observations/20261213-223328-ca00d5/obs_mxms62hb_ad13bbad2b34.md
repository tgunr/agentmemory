---
type: Observation
title: Looked up Subquadratic/SubQ pricing across three URLs
description: browser_exec scraping of subq.ai, docs.subq.ai/pricing, and subq.ai/docs
resource: agentmemory://observation/obs_mxms62hb_ad13bbad2b34
tags: ["Subquadratic pricing", "LLM token pricing per 1M tokens", "browser automation scraping", "404 documentation page", "observation"]
timestamp: 2026-12-14T04:36:35.471616+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 4
confidence: 1
---
# Summary

A browser script scanned three Subquadratic URLs to find pricing. The dedicated pricing docs URL 404s and the docs page had no pricing, but the main site surfaced headline token rates plus a longer set of per-1M-token figures that may need disambiguation.

## Facts
- https://subq.ai/pricing-style headline rates: $0.10 per 1M input tokens, $0.50 per 1M output tokens, $0.01 per 1M cached input tokens.
- https://docs.subq.ai/pricing returned a 404 "This page could not be found."
- https://subq.ai/docs page had title "🐴 Subquadratic — Efficiency is Intelligence" and no pricing/token lines matched.
- https://subq.ai page title: "🐴 SubQ Savant — 4M-token context for data-intensive work | Subquadratic".
- The subq.ai page also exposed additional USD per 1M token values: $0.10, $0.01, $0.50, $2.00, $0.10, $10.00, $0.50, $0.05, likely a multi-model/tier rate table with unclear labels in scraped text.
- Browser workspace directory: /Users/davec/.hermes/cache/browser-use/workspace/20261213_223328_ca00d5

## Concepts
- Subquadratic pricing
- LLM token pricing per 1M tokens
- browser automation scraping
- 404 documentation page

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20261213_223328_ca00d5`

_Importance: 4 · Confidence: 1_
