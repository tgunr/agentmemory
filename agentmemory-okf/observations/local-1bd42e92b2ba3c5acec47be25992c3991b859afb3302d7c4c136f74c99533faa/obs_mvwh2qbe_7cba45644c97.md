---
type: CommandRun
title: GPU price scraping from SecondHandSilicon and TheComparator
description: Fetched used/new GPU pricing via urllib for RTX 3090, 4080 Super, 4090, Tesla P40, RTX A4000
resource: agentmemory://observation/obs_mvwh2qbe_7cba45644c97
tags: ["web scraping", "GPU price comparison", "urllib HTML parsing", "precios de GPU", "commandrun"]
timestamp: 2026-10-31T14:04:21.048270+00:00
source: agentmemory
session_id: local-1bd42e92b2ba3c5acec47be25992c3991b859afb3302d7c4c136f74c99533faa
importance: 5
confidence: 1
---
# Summary

A Python script using urllib fetched product pages from SecondHandSilicon.com and TheComparator.tech to extract GPU pricing. It successfully retrieved average used prices for five cards from SecondHandSilicon and cheapest new tracked offers for three cards from TheComparator, demonstrating a working web-scraping pipeline for GPU market price monitoring.

## Facts
- SecondHandSilicon RTX 3090 average: $1327
- SecondHandSilicon RTX 4080 Super average: $1274
- SecondHandSilicon RTX 4090 average: $3102
- SecondHandSilicon Tesla P40 average: $288
- SecondHandSilicon RTX A4000 average: $957
- TheComparator RTX 3090 cheapest new offer: $2,561
- TheComparator RTX 4090 cheapest new offer: $4,999
- TheComparator RTX 4080 Super cheapest new offer: $2,099
- Script used regex to strip scripts/styles/tags and extract price patterns from HTML
- Workspace path: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_711d4c2bc7014bf98bda73be6a0cbb8d

## Concepts
- web scraping
- GPU price comparison
- urllib HTML parsing
- precios de GPU

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_711d4c2bc7014bf98bda73be6a0cbb8d`

_Importance: 5 · Confidence: 1_
