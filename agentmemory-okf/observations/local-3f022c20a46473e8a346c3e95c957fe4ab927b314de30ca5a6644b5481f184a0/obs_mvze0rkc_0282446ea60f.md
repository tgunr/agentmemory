---
type: CommandRun
title: GPU price scraping across three market sources
description: browser_exec ran Python script fetching used/new/average GPU prices
resource: agentmemory://observation/obs_mvze0rkc_0282446ea60f
tags: ["web scraping", "GPU price tracking", "market data collection", "commandrun"]
timestamp: 2026-11-02T15:02:09.027844+00:00
source: agentmemory
session_id: local-3f022c20a46473e8a346c3e95c957fe4ab927b314de30ca5a6644b5481f184a0
importance: 5
confidence: 1
---
# Summary

A Python script was executed via browser_exec to gather GPU pricing data from three websites using urllib with a browser User-Agent. It extracted used, new, average, and cheapest tracked prices for five NVIDIA GPU models and printed the results as JSON. This provides comparative market data for GPU hardware pricing.

## Facts
- Script scraped gpudojo.com, secondhandsilicon.com, and thecomparator.tech for NVIDIA GPU pricing
- Cards tracked: RTX 3090, RTX 4090, RTX 4080 Super, Tesla P40, RTX A4000
- GPUDojo results: RTX 3090 used $1,500/new $1,795; RTX 4090 used $3,300/new $2,094; RTX 4080 Super used $1,240/new $1,800; Tesla P40 used $345; RTX A4000 used $850/new $1,000
- SecondHandSilicon averages: RTX 3090 $1,328; RTX 4080 Super $1,276; RTX 4090 $3,119; Tesla P40 $288; RTX A4000 $957
- TheComparator cheapest new: RTX 3090 $2,561; RTX 4090 $4,999; RTX 4080 Super $2,099
- Workspace: /Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae

## Concepts
- web scraping
- GPU price tracking
- market data collection

## Files
- `/Users/davec/.hermes/profiles/ollama/cache/browser-use/workspace/cron_b99b9d2f2fcd_ee38547275474b698057194ae8d8e7ae`

_Importance: 5 · Confidence: 1_
