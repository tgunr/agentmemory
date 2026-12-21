---
type: FileRead
title: Viewed price-extraction skill reference
description: skill_view retrieved product-research skill file references/price-extraction.md
resource: agentmemory://observation/obs_mupo1yms_d1eb31bfbbf1
tags: ["price extraction", "web scraping", "regex HTML parsing", "structured data JSON-LD", "User-Agent header spoofing", "fileread"]
timestamp: 2026-10-01T15:05:36.913235+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

The skill_view tool read the product-research skill reference file references/price-extraction.md, which contains a recipe for confirming live prices without a browser session using HTTP fetch and regex. It covers header setup to avoid stub pages, ordered price extraction patterns with trust levels, reconciliation of conflicting prices, fallback strategies for marketplace stub pages, and dead SKU detection. This matters as guidance for reliable price extraction across different storefront types.

## Facts
- File references/price-extraction.md documents price extraction from product pages via plain HTTP fetch and regex over embedded structured data
- Fetch uses browser-like User-Agent and Accept-Language headers to avoid stub pages served to default Python clients
- Price patterns checked in order: og:price:amount meta, JSON-LD schema.org offers, GTM dataLayer currentPrice/originalPrice, embedded product shopPrice/price, IKEA priceNumeral
- Reconciliation rule: if og:price and currentPrice disagree, the lower analytics value is the price the buyer pays
- Marketplaces like Amazon may return stub documents to non-browser clients; fallbacks include brand storefront, retailer category page, or blocked-page-recovery/web-scraping skills
- Dead SKU detection: 200 response on generic category page with zero price matches means SKU not sold in that market; verify by grepping category page for model name

## Concepts
- price extraction
- web scraping
- regex HTML parsing
- structured data JSON-LD
- User-Agent header spoofing

## Files
- `references/price-extraction.md`

_Importance: 4 · Confidence: 1_
