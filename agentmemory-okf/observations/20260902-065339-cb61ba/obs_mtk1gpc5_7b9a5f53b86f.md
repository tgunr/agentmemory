---
type: discovery
title: Skill Discovery: session-consolidation
description: Architecture and pipeline for importing external AI chat histories
resource: agentmemory://observation/obs_mtk1gpc5_7b9a5f53b86f
tags: ["OKF (Open Knowledge Format)", "AgentMemory indexing", "Data ingestion pipeline", "Idempotent import", "Facet tagging", "REST API integration", "discovery"]
timestamp: 2026-09-02T11:54:40.320392+00:00
source: agentmemory
session_id: 20260902_065339_cb61ba
importance: 7
confidence: 1
---
# Summary

Discovered the 'session-consolidation' skill which defines the architecture for importing external AI chat logs (Grok, ChatGPT, Claude) into the local knowledge stack (OKF+AM). It details the specific scripts, file paths, and API requirements needed to ingest, index, and tag external data.

## Facts
- Pipeline: export file → OKF v0.1 markdown → AgentMemory index → facet-tag → project/archive placement.
- OKF bundle location: ~/data/consolidated-okf/bundle/
- Indexer script: ~/.hermes/scripts/okf_to_agentmemory.py (idempotent).
- Import manifest: ~/data/consolidated-okf/import-manifest.json (critical for preventing duplicates in full-history exports).
- AM REST API quirk: POST /agentmemory/facets requires targetType: "memory" and returns HTTP 200 even on error; must check resp["success"].
- Grok specific: uses _id (not id) and Mongo epoch ms for timestamps.

## Concepts
- OKF (Open Knowledge Format)
- AgentMemory indexing
- Data ingestion pipeline
- Idempotent import
- Facet tagging
- REST API integration

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/scripts/grok_to_okf.py`
- `~/.hermes/scripts/grok_tag.py`
- `~/data/consolidated-okf/import-manifest.json`
- `~/.hermes/plans/session-consolidation-plan.md`

_Importance: 7 · Confidence: 1_
