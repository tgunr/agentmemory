---
type: Search
title: Honcho Plastic Labs Agent Memory Research
description: Benchmarking and architectural overview of Honcho memory layer
resource: agentmemory://observation/obs_mt4d31b5_43bc4dff11ab
tags: ["peer modeling", "agent memory graph", "structured representation", "cross-peer modeling", "LongMem benchmark", "LoCoMo benchmark", "Peer Cards", "search"]
timestamp: 2026-08-22T12:35:39.231004+00:00
source: agentmemory
session_id: 20260822_073449_ac8029
importance: 7
confidence: 1
---
# Summary

The search identified the technical architecture of Honcho by Plastic Labs, which uses a peer-based graph structure for agent memory. It distinguishes itself from standard RAG by pre-computing structured facts and supporting multi-peer modeling through (observer, observed) pairs.

## Facts
- Honcho uses a "peer" primitive (human, AI, project, or idea) to model relationships.
- Memory is modeled as a graph of peer relationships rather than simple vector search.
- System uses background reasoning ("dreaming") to extract latent information (preferences, beliefs, facts) into structured representations.
- Collections are keyed by (observer, observed) peer pairs to support cross-peer modeling (e.g., "What Alice knows about Bob").
- Benchmark scores: 90.4% on LongMem S (92.6% with Gemini 3 Pro) and 89.9% on LoCoMo.
- Core components include Peer Cards (identity summaries) and Session context/summaries.

## Concepts
- peer modeling
- agent memory graph
- structured representation
- cross-peer modeling
- LongMem benchmark
- LoCoMo benchmark
- Peer Cards

## Files
- `https://github.com/plastic-labs/honcho`

_Importance: 7 · Confidence: 1_
