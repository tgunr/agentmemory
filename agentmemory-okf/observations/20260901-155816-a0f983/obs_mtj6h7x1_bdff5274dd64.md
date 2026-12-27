---
type: discovery
title: session-consolidation skill: import AI chat exports into OKF+AM
description: Viewed skill documentation for importing Grok/ChatGPT/Claude/Abacus exports into the local knowledge stack
resource: agentmemory://observation/obs_mtj6h7x1_bdff5274dd64
tags: ["AI chat history import", "OKF markdown", "AgentMemory index", "import manifest", "Grok export adapter", "OKF+AM pipeline", "discovery"]
timestamp: 2026-09-01T21:27:16.304566+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 4
confidence: 1
---
# Summary

Viewed the session-consolidation skill document which defines a proven pipeline for importing external AI chat histories into the local OKF+AgentMemory knowledge stack. The document details the full architecture including adapters, indexer, tagger, import manifest guard for full-history exports, AM REST API quirks, and an 8-step process from export inspection through verification and recording.

## Facts
- Skill name: session-consolidation; description: Import Grok/ChatGPT/Claude/Abacus exports into OKF+AM.
- Architecture proven 2026-08-31 with Grok, 121 conversations imported.
- Pipeline: export file → OKF v0.1 markdown → AgentMemory index → facet-tag → project/archive file placement.
- OKF bundle canonical copies at ~/data/consolidated-okf/bundle/ named <source>__<session_id>.md
- Indexer: ~/.hermes/scripts/okf_to_agentmemory.py — OKF → AM ingest, idempotent, skips existing ids.
- Import manifest at ~/data/consolidated-okf/import-manifest.json guards full-history re-exports; records {source, exported_file, sha256, imported_ids[], imported_at}.
- Adapter: ~/.hermes/scripts/grok_to_okf.py; Grok zip/dir → OKF, reusable per platform.
- Tagger: ~/.hermes/scripts/grok_tag.py — title-first classification → OKF frontmatter tags + AM facets; use --dry-run first.
- Plans at ~/.hermes/plans/session-consolidation-plan.md and ~/.hermes/plans/grok-merge-plan.md.
- Grok schema quirks: id field is _id not id, timestamps are Mongo epoch ms, response.message can be dict or plain string, workspace_id=None.
- AM REST API on localhost:3111 with Bearer token from ~/.agentmemory/.env AGENTMEMORY_SECRET; POST /agentmemory/facets requires targetType: "memory" and success must be checked in body, not just HTTP 200.
- 8-step pipeline: inspect export, adapter, index, classify+tag, project merge, archive remainder, verify, record.

## Concepts
- AI chat history import
- OKF markdown
- AgentMemory index
- import manifest
- Grok export adapter
- OKF+AM pipeline

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/scripts/grok_to_okf.py`
- `~/.hermes/scripts/grok_tag.py`
- `~/.hermes/plans/session-consolidation-plan.md`
- `~/.hermes/plans/grok-merge-plan.md`
- `~/data/consolidated-okf/bundle/`
- `~/data/consolidated-okf/import-manifest.json`

_Importance: 4 · Confidence: 1_
