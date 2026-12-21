---
type: Search
title: Hindsight LongMemEval 91.4% benchmark results
description: Web search on vectorize-io Hindsight agent memory and LongMemEval performance
resource: agentmemory://observation/obs_mt4d2utw_1eef30b30f30
tags: ["agent memory", "LongMemEval", "Hindsight memory system", "benchmark evaluation", "RAG", "knowledge graph", "search"]
timestamp: 2026-08-22T12:35:30.830999+00:00
source: agentmemory
session_id: 20260822_073449_ac8029
importance: 5
confidence: 1
---
# Summary

The search found Hindsight promoted as a learning-focused agent memory system with strong LongMemEval results, led by Gemini-3 at 91.4% overall on the 500-question S setting. The benchmark repo provides comparative tables and live results, making this useful for evaluating agent memory architecture rather than relying on model size alone.

## Facts
- Query was "Hindsight vectorize.io LongMemEval 91.4% accuracy agent memory plugin" with limit 5.
- Result 1 is the GitHub repo vectorize-io/hindsight, describing Hindsight as an agent memory system focused on learning over time; it claims state-of-the-art LongMemEval performance and the most accurate agent memory system tested.
- The same result points to live updated benchmark results at https://benchmarks.hindsight.vectorize.io/ and the repo vectorize-io/hindsight-benchmarks for LongMemEval and LoComo results, model leaderboards, and a visualizer.
- LongMemEval S setting with 500 questions: Hindsight with Gemini-3 scores 91.4% overall, the best reported result, with 97.1% single-session User, 96.4% single-session Assistant, 80.0% single-session Preference, 94.9% Knowledge Update, 91.0% Temporal Reasoning, and 87.2% Multi-session.
- Hindsight with OSS-120B scores 89.0% overall; Hindsight with OSS-20B scores 83.6% overall.
- The Full-context OSS-20B baseline scores 39.0% overall, so Hindsight OSS-20B is a +44.6 percentage point improvement; multi-session rises from 21.1% to 79.7% and Temporal Reasoning from 31.6% to 79.7%.
- Comparison systems in the same table include Full-context GPT-4o at 60.2%, Zep GPT-4o at 71.2%, Supermemory GPT-4o at 81.6%, and Supermemory GPT-5 at 84.6%.

## Concepts
- agent memory
- LongMemEval
- Hindsight memory system
- benchmark evaluation
- RAG
- knowledge graph

_Importance: 5 · Confidence: 1_
