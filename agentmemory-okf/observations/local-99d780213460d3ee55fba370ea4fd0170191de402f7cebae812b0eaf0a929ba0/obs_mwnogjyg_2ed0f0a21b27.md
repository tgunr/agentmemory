---
type: CommandRun
title: Run GPU Price Monitor Script
description: Executing gpu_price_monitor.sh to check hardware market prices
resource: agentmemory://observation/obs_mwnogjyg_2ed0f0a21b27
tags: ["GPU market pricing", "hardware procurement", "price monitoring", "commandrun"]
timestamp: 2026-11-19T15:00:50.052943+00:00
source: agentmemory
session_id: local-99d780213460d3ee55fba370ea4fd0170191de402f7cebae812b0eaf0a929ba0
importance: 2
confidence: 1
---
# Summary

The user executed a local bash script to aggregate current market pricing for various GPUs from multiple sources including GPUDojo, SecondHandSilicon, and Craigslist. This provides a snapshot of hardware costs for potential procurement or budgeting.

## Facts
- RTX 3090 used prices: GPUDojo (~$1,425), SecondHandSilicon (~$1,358), Craigslist (~$1,500)
- RTX 4090 used prices: GPUDojo (~$3,200), SecondHandSilicon (~$3,163)
- Tesla P40 used prices: GPUDojo (~$275), SecondHandSilicon (~$288)
- RTX A4000 used prices: GPUDojo (~$850), SecondHandSilicon (~$957)
- Craigslist listings found in Chicago area for 3090 and 4080 laptop

## Concepts
- GPU market pricing
- hardware procurement
- price monitoring

## Files
- `~/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 2 · Confidence: 1_
