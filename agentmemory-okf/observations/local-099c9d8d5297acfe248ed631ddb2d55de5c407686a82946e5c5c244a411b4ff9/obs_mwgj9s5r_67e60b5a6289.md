---
type: CommandRun
title: GPU Price Monitoring Script Execution
description: Running gpu_price_monitor.sh to aggregate hardware market data
resource: agentmemory://observation/obs_mwgj9s5r_67e60b5a6289
tags: ["GPU market pricing", "hardware price monitoring", "market aggregation", "commandrun"]
timestamp: 2026-11-14T15:01:12.574326+00:00
source: agentmemory
session_id: local-099c9d8d5297acfe248ed631ddb2d55de5c407686a82946e5c5c244a411b4ff9
importance: 2
confidence: 1
---
# Summary

The user executed a shell script to aggregate GPU market prices across multiple vendors including GPUDojo, SecondHandSilicon, TheComparator, and Craigslist. This provides a snapshot of current market values for both consumer and enterprise-grade NVIDIA hardware.

## Facts
- RTX 3090 used prices: ~$1,348 to $1,500 (Craigslist: $650 low-end outlier)
- RTX 4090 new prices: ~$4,899 to $4,970
- RTX 4080 Super used prices: ~$1,240 to $1,279
- Tesla P40 used prices: ~$288 to $384
- RTX A4000 used prices: ~$850 to $957

## Concepts
- GPU market pricing
- hardware price monitoring
- market aggregation

## Files
- `~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 2 · Confidence: 1_
