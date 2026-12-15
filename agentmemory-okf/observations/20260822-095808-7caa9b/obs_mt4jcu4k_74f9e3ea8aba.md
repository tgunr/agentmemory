---
type: CommandRun
title: Analyze Model Benchmark Results
description: Evaluating language model performance on Hermes-specific queries
resource: agentmemory://observation/obs_mt4jcu4k_74f9e3ea8aba
tags: ["LLM benchmarking", "hallucination analysis", "Hermes framework", "model evaluation", "commandrun"]
timestamp: 2026-08-22T15:31:14.176216+00:00
source: agentmemory
session_id: 20260822_095808_7caa9b
importance: 5
confidence: 1
---
# Summary

The user executed a Python script to process benchmark JSON data, calculating average latency and quality scores for various LLMs. The analysis highlights which models possess specific knowledge of the Hermes system versus those that hallucinate capabilities.

## Facts
- Benchmarks measured across multiple models using three specific prompts (P1: skill sets vs performance, P2: Hermes TUI session resumption, P3: Hermes session merging).
- Cohere/north-mini-code:free ranked highest in quality (1.67) with consistent answers.
- Tencent/hy3:free scored 1.5, showing good Hermes awareness for P3.
- Many models failed P2 and P3 by fabricating commands or confusing the Hermes framework with other tools (e.g., Weechat or Langchain).

## Concepts
- LLM benchmarking
- hallucination analysis
- Hermes framework
- model evaluation

## Files
- `/tmp/kilo_free_bench.json`

_Importance: 5 · Confidence: 1_
