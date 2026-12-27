---
type: FileRead
title: Viewed session-consolidation skill definition
description: Import Grok/ChatGPT/Claude/Abacus exports into OKF+AM pipeline
resource: agentmemory://observation/obs_mti5cxd5_040c4c5bf514
tags: ["session consolidation", "OKF format", "AgentMemory indexing", "import manifest guard", "title-first classification", "facet tagging", "AM REST API quirks", "fileread"]
timestamp: 2026-09-01T04:08:10.214379+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 7
confidence: 1
---
# Summary

The session-consolidation skill was viewed, revealing a documented pipeline for importing external AI chat exports (Grok, ChatGPT, Claude, Abacus) into a local knowledge stack. It covers schema inspection, adapter creation, AgentMemory indexing, title-first facet tagging, project merging, archiving, verification, and manifest recording. Key gotchas include the full-history-export guard, dead registry paths, and AM API quirks like facets requiring targetType.

## Facts
- Skill defines end-to-end pipeline: export file → OKF v0.1 markdown → AgentMemory index → facet-tag → project/archive file placement
- OKF bundle location: ~/data/consolidated-okf/bundle/, canonical copies named <source>__<session_id>.md
- Indexer: ~/.hermes/scripts/okf_to_agentmemory.py (idempotent, skips existing; KNOWN_SOURCES patched for platform prefixes)
- Helper CLI: ~/.hermes/scripts/am.py (search, health)
- Import manifest: ~/data/consolidated-okf/import-manifest.json — full-history-export guard recording {source, exported_file, sha256, imported_ids[], imported_at}
- Adapter: ~/.hermes/scripts/grok_to_okf.py (Grok zip/dir → OKF; pattern reusable per platform)
- Tagger: ~/.hermes/scripts/grok_tag.py (title-first keyword classification; --dry-run first)
- Plans: ~/.hermes/plans/session-consolidation-plan.md and grok-merge-plan.md
- Adapters must skip ids already in manifest imported_ids[] and append new ones per run (verified 0 new docs on re-run)
- AM REST API at localhost:3111 with Bearer token from ~/.agentmemory/.env AGENTMEMORY_SECRET
- Facets POST must include targetType "memory" (action|memory|observation); missing it returns HTTP 200 with error body — always check resp["success"]
- Project merge requires ls-ing target path first; registry paths may be dead (Leveler example)
- Grok schema quirks: responses use _id not id, Mongo epoch ms timestamps, response.message can be dict or string, all workspace_id=None

## Concepts
- session consolidation
- OKF format
- AgentMemory indexing
- import manifest guard
- title-first classification
- facet tagging
- AM REST API quirks

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/scripts/grok_to_okf.py`
- `~/.hermes/scripts/grok_tag.py`
- `~/data/consolidated-okf/import-manifest.json`
- `~/.hermes/plans/session-consolidation-plan.md`
- `~/.hermes/plans/grok-merge-plan.md`

_Importance: 7 · Confidence: 1_
