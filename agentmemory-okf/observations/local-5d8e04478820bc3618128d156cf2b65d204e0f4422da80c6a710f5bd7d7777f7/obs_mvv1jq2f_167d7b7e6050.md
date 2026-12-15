---
type: CommandRun
title: Run GPU Price Monitor Script
description: Execution of local shell script to aggregate GPU market data
resource: agentmemory://observation/obs_mvv1jq2f_167d7b7e6050
tags: ["GPU price monitoring", "market data aggregation", "hardware procurement", "commandrun"]
timestamp: 2026-10-30T14:01:53.843117+00:00
source: agentmemory
session_id: local-5d8e04478820bc3618128d156cf2b65d204e0f4422da80c6a710f5bd7d7777f7
importance: 3
confidence: 1
---
# Summary

Executed a bash script via Python to scrape and compile current GPU market prices. This provides a snapshot of used and new pricing across multiple specialized vendors and local classifieds for hardware procurement decisions.

## Facts
- Script location: /Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh
- Aggregated data from GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay
- RTX 3090 used prices range from $550 (Craigslist) to $1,324 (average)
- RTX 4090 new prices observed around $2,073 (GPUDojo) to $4,999 (TheComparator)
- Craigslist Chicago listings found for RTX 3090 and RTX 4080 laptop

## Concepts
- GPU price monitoring
- market data aggregation
- hardware procurement

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 3 · Confidence: 1_
