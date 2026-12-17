---
type: CommandRun
title: Run GPU Price Monitor Script
description: Executing shell script to aggregate GPU market prices
resource: agentmemory://observation/obs_mur188bq_4902e4b01ba7
tags: ["GPU market pricing", "price monitoring", "hardware procurement", "commandrun"]
timestamp: 2026-10-02T14:02:10.594675+00:00
source: agentmemory
session_id: cron_b99b9d2f2fcd_20261002_090100
importance: 3
confidence: 1
---
# Summary

The user executed a local shell script to scrape and aggregate current market prices for specific GPU models from various vendors including GPUDojo and SecondHandSilicon. This provides a baseline for hardware procurement costs.

## Facts
- RTX 3090 used prices: $1,425 (GPUDojo) and ~$1,254 (SecondHandSilicon)
- Tesla P40 used prices: ~$345 (GPUDojo)
- RTX 4080 Super averages ~$1,234 (SecondHandSilicon)
- Craigslist Chicago listings currently show no parseable results for target GPUs

## Concepts
- GPU market pricing
- price monitoring
- hardware procurement

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 3 · Confidence: 1_
