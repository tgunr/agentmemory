---
type: FileRead
title: Read AI agent memory benchmark comparison document
description: Read /Volumes/AI/agentmemory/benchmark/COMPARISON.md comparing agentmemory to other memory systems
resource: agentmemory://observation/obs_mt4d4ss4_0d614871c5af
tags: ["LongMemEval-S", "LoCoMo", "retrieval accuracy R@5", "BM25 vector hybrid search", "knowledge graph BFS", "memory consolidation tiers", "memory decay Ebbinghaus", "MCP server", "fileread"]
timestamp: 2026-08-22T12:37:01.489332+00:00
source: agentmemory
session_id: 20260822_073449_ac8029
importance: 3
confidence: 1
---
# Summary

The read returned a benchmark and feature comparison for agentmemory versus other AI memory systems. It emphasizes that agentmemory's 95.2% LongMemEval-S result is the only independently reproducible figure, while competitor numbers are vendor claims on different benchmarks or harnesses.

## Facts
- The document compares agentmemory against persistent AI memory solutions, with all numbers from published benchmarks or public repositories and links to primary sources where possible.
- LongMemEval-S has 500 questions, about 115K tokens per question, and about 48 sessions per question; it measures long-term memory retrieval.
- agentmemory scored 95.2% R@5 on LongMemEval-S using BM25 plus vector search and all-MiniLM-L6-v2 embeddings with no API key.
- agentmemory BM25-only scored 86.2% R@5 on LongMemEval-S as a fallback when no embedding provider is available.
- MemPalace reports about 96.6% R@5 on LongMemEval-S, vendor-published and not independently reproduced; it is vector-only with a larger embedding model and has no hooks, MCP, or multi-agent integration.
- oracleagentmemory reports 94.4% on LongMemEval, vendor-published using GPT-5.5 at xhigh reasoning and requiring Oracle AI Database; it was not reproduced by the document.
- Letta/MemGPT reports 83.2% and Mem0 reports 68.5%, both on LoCoMo rather than LongMemEval.
- The document cautions that only agentmemory's 95.2% is its own measured and reproducible result; other numbers are vendor claims on different benchmarks or harnesses and were not independently reproduced.
- agentmemory uses 12 lifecycle hooks for auto-capture; competitors are manual, API-side extraction, or agent self-edits.
- agentmemory search is BM25 plus vector plus graph; MemPalace is vector-only with a large model; Hippo uses decay-weighted search; Mem0 uses vector plus graph; Letta uses vector archival search; Khoj uses semantic search; supermemory uses vector plus RAG; oracleagentmemory uses vector plus semantic search.
- agentmemory supports multi-agent coordination via leases, signals, and a mesh; most competitors lack it or are runtime-internal, scoped to user/agent/thread, or multi-agent shared.
- agentmemory has no framework lock-in and no external dependencies; Mem0 needs Qdrant or pgvector, Letta needs Postgres plus vector, Khoj needs multiple dependencies, supermemory is cloud-only managed, MemPalace uses a vector store, and oracleagentmemory needs Oracle AI Database; Hippo has no external dependencies.
- agentmemory is self-hostable by default; Mem0 and Letta support optional self-hosting, Khoj and Hippo are self-hostable, MemPalace is self-hostable, and supermemory is cloud-only.
- agentmemory includes entity extraction plus BFS knowledge graph, Ebbinghaus and tiered memory decay, four-tier consolidation from working to episodic to semantic to procedural, and Jaccard-base version/supersession; Mem0 has Mem0g, Hippo has episodic plus semantic tiers and half-lives, and Letta has OS-inspired tiers.

## Concepts
- LongMemEval-S
- LoCoMo
- retrieval accuracy R@5
- BM25 vector hybrid search
- knowledge graph BFS
- memory consolidation tiers
- memory decay Ebbinghaus
- MCP server
- lifecycle hooks
- multi-agent coordination
- self-hosting

## Files
- `/Volumes/AI/agentmemory/benchmark/COMPARISON.md`

_Importance: 3 · Confidence: 1_
