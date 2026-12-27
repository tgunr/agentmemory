---
type: CommandRun
title: IKEA product page scraping returned generic pages, no price data
description: Python script using urllib and regex failed to extract product details from IKEA US URLs
resource: agentmemory://observation/obs_mumnpjfq_ee706eb3b6b8
tags: ["web scraping", "IKEA product page", "client-side rendering", "regex HTML parsing", "urllib", "commandrun"]
timestamp: 2026-09-29T12:32:38.819752+00:00
source: agentmemory
session_id: 20260929_071815_cfed8c
importance: 4
confidence: 1
---
# Summary

A Python script attempted to scrape product title, price, and description from two IKEA US product pages using urllib with a browser User-Agent and multiple regex patterns. Both requests succeeded but returned IKEA's generic products landing page instead of product-specific content, yielding no prices or product descriptions. This suggests the pages rely on client-side JavaScript rendering or bot detection that prevented the server-rendered HTML from containing product data.

## Facts
- Fetched https://www.ikea.com/us/en/p/muren-recliner-remmarn-light-grey-60438550/ and https://www.ikea.com/us/en/p/gistad-recliner-kelinge-red-s79347322/
- Both URLs returned HTTP 200 with generic "Products - IKEA" title instead of product-specific pages
- All price extraction patterns returned empty: og:price:amount, JSON price, and $ amount regexes
- Description meta tag contained generic IKEA marketing text, not product description
- Likely caused by client-side JavaScript rendering or anti-bot protection blocking raw HTML content
- Code execution completed successfully in 1.35 seconds with exit code 0

## Concepts
- web scraping
- IKEA product page
- client-side rendering
- regex HTML parsing
- urllib

_Importance: 4 · Confidence: 1_
