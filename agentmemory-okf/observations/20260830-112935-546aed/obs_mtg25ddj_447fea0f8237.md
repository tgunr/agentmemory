---
type: CommandRun
title: Extracted basic-memory graph into /tmp/bm_graph_full.json
description: SQLite memory.db parsed into nodes, real edges, and derived shared-tag edges
resource: agentmemory://observation/obs_mtg25ddj_447fea0f8237
tags: ["knowledge graph", "basic-memory", "SQLite extraction", "shared-tag edges", "commandrun"]
timestamp: 2026-08-30T17:02:46.510373+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

A Python script queried the basic-memory SQLite database, extracting entities, relations, and observations, then wrote a combined graph JSON to /tmp. Because basic-memory has only 8 explicit relations, 250 derived edges were generated from shared tags to make the graph usable for visualization. The dataset is heavily dominated by session-summary notes tagged agentmemory.

## Facts
- Source database: /Users/davec/.basic-memory/memory.db
- Output file written: /tmp/bm_graph_full.json
- Real edges: 8; derived (shared-tag) edges: 250
- Top folders: summary (68), system-updates (18), MCP/prompts/systems (17 each)
- Top tags: agentmemory (56), session-summary (56), project-hermes (30), session-initialization (23), project-davec (18)
- Derived edges connect notes sharing at least one tag (Jaccard-style); groups larger than 12 connect via a hub node
- Real edges include 7 "**" links from "API Keys and Tokens Index" plus a "links_to" edge from "Agent Prompt"

## Concepts
- knowledge graph
- basic-memory
- SQLite extraction
- shared-tag edges

## Files
- `/Users/davec/.basic-memory/memory.db`
- `/tmp/bm_graph_full.json`

_Importance: 5 · Confidence: 1_
