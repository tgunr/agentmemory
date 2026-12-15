---
type: CommandRun
title: Run GPU Price Monitor Script
description: Executing local shell script to aggregate GPU market data
resource: agentmemory://observation/obs_mw6j6cr1_023dd3f527f5
tags: ["GPU market pricing", "Hardware procurement", "Price monitoring", "NVIDIA RTX", "commandrun"]
timestamp: 2026-11-07T15:00:51.080514+00:00
source: agentmemory
session_id: local-699766b474e825d212b35b92e4b9779c43ce00d9014f5ff0b7c2efc7fd6051ea
importance: 3
confidence: 1
---
# Summary

The user executed a custom GPU price monitoring script. The output provides a comprehensive snapshot of current market prices for various NVIDIA GPUs across multiple retailers and local listings, useful for hardware procurement decisions.

## Facts
- RTX 3090 used prices range from $550 (Craigslist) to $1,500 (GPUDojo)
- RTX 4090 new prices are approximately $4,800 (GPUDojo) to $4,999 (TheComparator)
- Tesla P40 used prices average around $288-$339
- RTX A4000 used prices average around $850-$957
- Data aggregated from GPUDojo, SecondHandSilicon, TheComparator, Craigslist, and eBay

## Concepts
- GPU market pricing
- Hardware procurement
- Price monitoring
- NVIDIA RTX

## Files
- `~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 3 · Confidence: 1_
