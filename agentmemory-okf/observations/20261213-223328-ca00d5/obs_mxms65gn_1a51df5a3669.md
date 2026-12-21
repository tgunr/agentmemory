---
type: CommandRun
title: Browser scraping of subq.ai pricing and benchmark table
description: browser_exec navigated to https://subq.ai and extracted model pricing/benchmark data
resource: agentmemory://observation/obs_mxms65gn_1a51df5a3669
tags: ["web scraping", "LLM pricing comparison", "browser automation", "benchmark evaluation", "commandrun"]
timestamp: 2026-12-14T04:36:39.335539+00:00
source: agentmemory
session_id: 20261213_223328_ca00d5
importance: 5
confidence: 1
---
# Summary

A browser automation script loaded subq.ai, located the pricing section via text search for 'usd per 1m', and printed surrounding content. The output reveals SubQ Savant's pricing and benchmark positioning relative to competing models, showing Savant is substantially cheaper than Sonnet 5.5 while being competitive on intelligence and reasoning benchmarks.

## Facts
- Tool: browser_exec, task_id: 20261213_223328_ca00d5, status: ok, duration: 1161ms
- URL visited: https://subq.ai; extracted page innerText via JS
- Models compared: SubQ Savant, Sonnet 5.5, Haiku 5.5, Gemini Hydrogen, GPT-6 Luna, Terra 6.1
- Standard pricing (USD per 1M tokens): Savant $0.10 input / $0.01 cached / $0.50 output; Sonnet 5.5 $2.00 / $0.10 / $10.00; Haiku 5.5 $0.50 / $0.05 / $2.50; Luna 6 $1.50 / $0.075 / $7.50; Hydrogen $0.20 / $0.02 / $0.75
- Long-context pricing: Savant $0.02 cached / $0.20 input / $0.75 output; Luna 6 $0.05 / $0.50 / $2.50; Haiku 5.5 $0.075 / $1.50 / $7.50; Hydrogen $0.10 / $2.00 / $7.50; Terra 6.1 $0.10 / $2.00 / $10.00
- Benchmarks included: RULER at 4M (Savant 92.6), AA-LCR multi-document reasoning, LongBench V2 8K-2M (Savant 68), Fin-RATE, DeepSWE avg@4, GPQA Diamond scientific reasoning
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/20261213_223328_ca00d5

## Concepts
- web scraping
- LLM pricing comparison
- browser automation
- benchmark evaluation

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/20261213_223328_ca00d5`

_Importance: 5 · Confidence: 1_
