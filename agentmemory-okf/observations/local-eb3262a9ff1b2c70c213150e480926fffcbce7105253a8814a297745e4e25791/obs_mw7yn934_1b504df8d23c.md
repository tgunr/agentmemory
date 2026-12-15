---
type: CommandRun
title: GPU Price Monitor Execution
description: Running gpu_price_monitor.sh to scrape market data
resource: agentmemory://observation/obs_mw7yn934_1b504df8d23c
tags: ["GPU market pricing", "web scraping", "price monitoring", "commandrun"]
timestamp: 2026-11-08T15:01:39.898090+00:00
source: agentmemory
session_id: local-eb3262a9ff1b2c70c213150e480926fffcbce7105253a8814a297745e4e25791
importance: 3
confidence: 1
---
# Summary

The gpu_price_monitor.sh script was executed to retrieve current market pricing for various GPUs from multiple sources including SecondHandSilicon, TheComparator, and Craigslist. The output provides a comparison of average used prices versus live local listings.

## Facts
- RTX 3090 averages $1341 on SecondHandSilicon; Craigslist listings found ranging from $550 to $2500.
- RTX 4080 Super averages $1279 on SecondHandSilicon.
- RTX 4090 averages $3136 on SecondHandSilicon.
- Tesla P40 averages $288 on SecondHandSilicon.
- RTX A4000 averages $957 on SecondHandSilicon.

## Concepts
- GPU market pricing
- web scraping
- price monitoring

## Files
- `~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 3 · Confidence: 1_
