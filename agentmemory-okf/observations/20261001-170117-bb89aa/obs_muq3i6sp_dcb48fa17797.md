---
type: Observation
title: Viewed product-research skill definition
description: skill_view tool call returned full skill content and procedure
resource: agentmemory://observation/obs_muq3i6sp_dcb48fa17797
tags: ["product research", "vendor sourcing", "price verification", "skill definition", "observation"]
timestamp: 2026-10-01T22:18:08.231008+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the complete definition of the product-research skill, which guides agents in finding real sources, URLs, and verified costs for purchasable items. The skill outlines a four-step procedure for category resolution, multi-source searching, live price verification from embedded structured data, and ranked presentation of verified seller options.

## Facts
- Skill name: product-research, version 0.1.0, author Hermes Agent, license MIT
- Description: Find real sources and verified costs for purchasable items.
- Tags: Shopping, Research, Sourcing, Vendors, Materials
- Related skill: product-price-monitor (for monitoring price changes over time)
- Platforms: linux, macos, windows
- Procedure: resolve category/spec term, search current sources, verify live URLs and pricing via structured data, present ranked options
- References references/price-extraction.md for fetch + parse recipe
- Pitfalls warn against conflating MSRP/list/sale price, using unverified snippets, and presenting regional pricing as universal

## Concepts
- product research
- vendor sourcing
- price verification
- skill definition

## Files
- `references/price-extraction.md`

_Importance: 3 · Confidence: 1_
