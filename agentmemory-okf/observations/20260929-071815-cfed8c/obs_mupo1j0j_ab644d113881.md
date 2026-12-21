---
type: discovery
title: Product research skill viewed
description: skill_view for product-research
resource: agentmemory://observation/obs_mupo1j0j_ab644d113881
tags: ["product research", "vendor sourcing", "price verification", "structured data extraction", "discovery"]
timestamp: 2026-10-01T15:05:16.672215+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 3
confidence: 1
---
# Summary

The agent viewed the product-research skill definition, which defines how to find and verify real purchasing sources and costs for concrete items. The skill emphasizes resolving trade category and spec terms before searching, verifying live URLs and pricing directly from product pages rather than snippets or roundups, and presenting ranked seller options with direct URLs and confirmed prices. A critical pitfall is conflating meta tag original prices with live prices embedded in analytics payloads.

## Facts
- Skill name: product-research, description: Find real sources and verified costs for purchasable items
- Tags: Shopping, Research, Sourcing, Vendors, Materials; related skill: product-price-monitor
- Author: Hermes Agent, version 0.1.0, license MIT, platforms: linux, macos, windows
- Procedure: resolve category/spec term, search current sources, verify live URLs and pricing, present ranked options
- Key pitfall: og:price:amount meta tag often carries original price while GTM dataLayer currentPrice/shopPrice carries live price
- Verification requires 2-3 live sources with direct URLs, prices read from pages fetched this session
- References price-extraction recipe at references/price-extraction.md

## Concepts
- product research
- vendor sourcing
- price verification
- structured data extraction

## Files
- `references/price-extraction.md`

_Importance: 3 · Confidence: 1_
