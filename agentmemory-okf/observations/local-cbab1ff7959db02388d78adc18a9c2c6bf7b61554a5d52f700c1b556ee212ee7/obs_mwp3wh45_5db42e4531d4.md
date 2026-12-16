---
type: CommandRun
title: Run GPU Price Monitor Script
description: Executing local shell script to aggregate GPU market prices
resource: agentmemory://observation/obs_mwp3wh45_5db42e4531d4
tags: ["GPU market pricing", "price monitoring", "hardware procurement", "commandrun"]
timestamp: 2026-11-20T15:00:53.278006+00:00
source: agentmemory
session_id: local-cbab1ff7959db02388d78adc18a9c2c6bf7b61554a5d52f700c1b556ee212ee7
importance: 2
confidence: 1
---
# Summary

The user executed a local bash script to retrieve real-time market data for various GPUs. This provides a snapshot of current used and new pricing across multiple vendors and platforms.

## Facts
- RTX 3090 used prices range from $1,362 (SecondHandSilicon) to $1,500 (GPUDojo/Craigslist).
- RTX 4090 new prices start around $4,500 (GPUDojo).
- Tesla P40 used prices average around $288-$330.
- The script scrapes/aggregates data from GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay.

## Concepts
- GPU market pricing
- price monitoring
- hardware procurement

## Files
- `~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 2 · Confidence: 1_
