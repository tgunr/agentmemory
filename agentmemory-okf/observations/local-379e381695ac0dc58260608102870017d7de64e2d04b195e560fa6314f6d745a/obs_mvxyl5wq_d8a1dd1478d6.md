---
type: CommandRun
title: Run GPU Price Monitor Script
description: Executing local bash script for hardware market analysis
resource: agentmemory://observation/obs_mvxyl5wq_d8a1dd1478d6
tags: ["GPU market pricing", "web scraping", "hardware price monitoring", "commandrun"]
timestamp: 2026-11-01T15:02:20.697800+00:00
source: agentmemory
session_id: local-379e381695ac0dc58260608102870017d7de64e2d04b195e560fa6314f6d745a
importance: 3
confidence: 1
---
# Summary

The agent executed a specialized bash script to scrape and aggregate current GPU market prices. This provides a snapshot of used and new hardware pricing across multiple vendors and local classifieds to assist in purchasing decisions.

## Facts
- Executed /Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh
- Aggregated data from GPUDojo, SecondHandSilicon, TheComparator, and Craigslist
- Identified low-cost RTX 3090 listings on Craigslist (e.g., $550 and $650 in South Chicagoland)
- RTX 4090 used prices start around $3,600 (GPUDojo) and $3,117 (SecondHandSilicon)

## Concepts
- GPU market pricing
- web scraping
- hardware price monitoring

## Files
- `/Users/davec/.hermes/profiles/ollama/scripts/gpu_price_monitor.sh`

_Importance: 3 · Confidence: 1_
