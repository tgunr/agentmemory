---
type: Search
title: Searched past sessions for memory-tool comparison (agentmemory)
description: Query "session storage format" returned a memory-tools comparison session rather than storage-format documentation.
resource: agentmemory://observation/obs_mt4o1cpb_7fa355d0ace2
tags: ["memory engine", "agentmemory", "LongMemEval-S benchmark", "LoCoMo benchmark", "MCP server", "SQLite", "RRF fusion", "knowledge graph", "search"]
timestamp: 2026-08-22T17:42:16.457350+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 5
confidence: 1
---
# Summary

A session search for "session storage format" surfaced a prior conversation comparing memory tools, centered on the local agentmemory engine and its benchmark results. The results are useful for context on memory architecture and evaluation claims but do not document the current session storage format.

## Facts
- session_search query "session storage format" (limit 8, sort newest, mode discover, detail adaptive) returned one matching session, with no results specific to session storage format.
- Matching session 20260822_074946_306990, dated August 22, 2026 07:35 AM, source desktop, model upstage/solar-pro4:free, title "Compare memory tools and recommend agentmemory alternative", matched assistant message id 74850.
- That session compared agentmemory against Honcho (Plastic Labs, peer-graph primitive), Hindsight (vectorize.io, 91.4% LongMemEval), Mem0 (cloud-focused), Letta (formerly MemGPT), Zep/Graphiti (temporal knowledge graphs), OpenViking, Holographic, RetainDB, and ByteRover.
- Benchmark standards cited: LongMemEval-S (500 questions, ~115K tokens/session, 48 sessions), LoCoMo (1,540 questions), and BEAM (1M/10M token scale).
- agentmemory described as self-hosted memory engine plus MCP server (npm, Apache-2.0) running on SQLite + iii-engine with zero external DBs; 95.2% R@5 on LongMemEval-S reproducible from eval/, BM25+vector+graph RRF fusion, 88.2% MRR, BM25-only fallback 86.2%, 12 lifecycle hooks, ~170K tokens/year (about $10/yr with API embeddings, $0 with local all-MiniLM-L6-v2), 4-tier consolidation Working to Episodic to Semantic to Procedural with Ebbinghaus decay and Jaccard supersession, entity extraction plus BFS/Dijkstra graph traversal, ~7,000 GitHub stars, 1,423+ tests, single maintainer Rohit Ghumare, v1.0 target Q1 2027.
- Reproducibility caveat: only agentmemory's 95.2% is independently reproducible; MemPalace ~96.6% and oracleagentmemory 94.4% are vendor self-reported on LongMemEval, while Letta 83.2% and Mem0 68.5% report on LoCoMo, a different dataset.
- Earlier work in the same session referenced PR #4154 regressions (response format handling broken, v2 filter API dropped, keyword_search unused, custom_instructions missing, run_id/session scoping dropped, mem0_context tool dropped) salvaged onto main as PR #4623.

## Concepts
- memory engine
- agentmemory
- LongMemEval-S benchmark
- LoCoMo benchmark
- MCP server
- SQLite
- RRF fusion
- knowledge graph
- benchmark reproducibility

## Files
- `eval/`
- `DESIGN.md`

_Importance: 5 · Confidence: 1_
