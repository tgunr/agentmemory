---
type: CommandRun
title: Run GPU Price Monitor Script
description: Executing local shell script for real-time GPU market data
resource: agentmemory://observation/obs_mwf3uoo7_2bf55252d92f
tags: ["GPU market pricing", "hardware procurement", "shell script automation", "commandrun"]
timestamp: 2026-11-13T15:01:48.001163+00:00
source: agentmemory
session_id: local-692b63fdab2f8284b824cbbaea489d12caa7ad632f1f8332eaae98b04d38025b
importance: 3
confidence: 1
---
# Summary

The user executed a custom monitoring script to aggregate current GPU market pricing across multiple vendors and classifieds. This provides a snapshot of hardware costs for potential procurement or market analysis.

## Facts
- RTX 3090 used prices range from $550 (Craigslist) to $1,500 (GPUDojo)
- RTX 4090 new prices are approximately $4,990
- Tesla P40 used prices are around $288-$384
- Data sources include GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay

## Concepts
- GPU market pricing
- hardware procurement
- shell script automation

## Files
- `~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 3 · Confidence: 1_
