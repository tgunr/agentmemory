---
type: CommandRun
title: Run GPU price monitor script
description: Executing gpu_price_monitor.sh to fetch market data
resource: agentmemory://observation/obs_mw3obcs3_454334ea83b7
tags: ["GPU market pricing", "hardware procurement", "price monitoring", "commandrun"]
timestamp: 2026-11-05T15:01:23.951918+00:00
source: agentmemory
session_id: local-e2c4a9258c72da080d6edb8a7820a9faa459fb5167d5a183fb169e6c1673ee72
importance: 2
confidence: 1
---
# Summary

The user executed a local shell script to aggregate GPU market prices from multiple sources including GPUDojo, SecondHandSilicon, TheComparator, and Craigslist. This provides a snapshot of current used and new hardware costs for potential procurement decisions.

## Facts
- RTX 3090 used prices range from $550 (Craigslist) to $1,500 (GPUDojo).
- RTX 4090 new prices are approx $4,800 (GPUDojo) to $4,999 (TheComparator).
- RTX 4080 Super used is approx $1,220 (GPUDojo) to $1,276 (SecondHandSilicon).
- Tesla P40 used is approx $288-$339.
- RTX A4000 used is approx $850-$957.

## Concepts
- GPU market pricing
- hardware procurement
- price monitoring

## Files
- `~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 2 · Confidence: 1_
