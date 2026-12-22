---
type: CommandRun
title: Searched Vevor page body for price patterns 169.9 and 207.90
description: execute_code tool ran Python regex search on pages["vevor"] HTML body
resource: agentmemory://observation/obs_mumnhh0a_a2a9e25b9d06
tags: ["HTML scraping", "price extraction", "e-commerce product data", "JSON-LD structured data", "Open Graph meta tags", "commandrun"]
timestamp: 2026-09-29T12:26:22.422286+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

Executed Python code to locate price values 169.9 and 207.90 within a cached Vevor product page. The prices appear across multiple data layers: Open Graph meta tags, JSON-LD schema, Google Tag Manager dataLayer, and embedded product JavaScript objects, confirming current price 169.9 USD and original price 207.90 USD for a VEVOR office chair.

## Facts
- Code searched pages["vevor"] body using re.finditer for patterns '169\.9' and '207\.90'
- Matches found in Open Graph meta tags: og:price:amount=207.90, og:price:currency=USD
- Matches found in JSON-LD structured data with priceCurrency=USD and price=207.90
- Matches found in Google dataLayer: totalvalue=169.9, currency=USD, pagetype=product
- Product records show price=169.9, shopPrice=169.9, originalPrice=207.9, currentPrice=169.9
- Product title: VEVOR Reclining Office Chair with Footrest, Heavy Duty PU Leather Wide Office Chair
- Product SKU: LBYZXKPGDJT0U1Z5NV0, category: Executive Chairs / Furniture

## Concepts
- HTML scraping
- price extraction
- e-commerce product data
- JSON-LD structured data
- Open Graph meta tags

## Files
- `pages["vevor"]`

_Importance: 4 · Confidence: 1_
