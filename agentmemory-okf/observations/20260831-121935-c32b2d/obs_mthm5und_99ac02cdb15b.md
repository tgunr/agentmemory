---
type: FileRead
title: Viewed session-consolidation skill definition
description: Import Grok/ChatGPT/Claude/Abacus exports into OKF+AM pipeline
resource: agentmemory://observation/obs_mthm5und_99ac02cdb15b
tags: ["OKF bundle", "AgentMemory indexing", "import manifest guard", "facet tagging", "session consolidation", "fileread"]
timestamp: 2026-08-31T19:10:47.397442+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 6
confidence: 1
---
# Summary

Loaded the session-consolidation skill describing the end-to-end pipeline for importing AI chat exports into the OKF+AgentMemory stack. It documents canonical paths, the idempotent import manifest guard, an 8-step pipeline, and critical AM REST API quirks (especially facets targetType requirement). Grok-specific schema notes from the proven run are included.

## Facts
- Skill: session-consolidation — imports external AI chat histories into local knowledge stack (export → OKF v0.1 markdown → AgentMemory index → facet-tag → project/archive placement)
- OKF bundle canonical copies at ~/data/consolidated-okf/bundle/ named <source>__<session_id>.md
- Indexer: ~/.hermes/scripts/okf_to_agentmemory.py (idempotent, skips existing; KNOWN_SOURCES patched for platform prefixes; grok_tag.py complements for re-indexing after frontmatter edits)
- Helper CLI: ~/.hermes/scripts/am.py (search/health); Adapter: ~/.hermes/scripts/grok_to_okf.py; Tagger: ~/.hermes/scripts/grok_tag.py (--dry-run first)
- Import manifest: ~/data/consolidated-okf/import-manifest.json — full-history-export guard recording {source, exported_file, sha256, imported_ids[], imported_at}; adapters must skip imported_ids and append new ones
- Pipeline: 1 inspect export schema, 2 adapter to OKF, 3 index via okf_to_agentmemory.py, 4 classify+tag (title-first keywords; body matching over-captures), 5 project merge with INDEX.md, 6 archive remainder, 7 verify facets/project_list/search, 8 record manifest+plan+lessons
- AM REST API at localhost:3111, Bearer from ~/.agentmemory/.env AGENTMEMORY_SECRET; POST /agentmemory/facets requires targetType "memory" plus targetId/dimension/value; missing targetType yields HTTP 200 error body — always check resp["success"]
- Proven 2026-08-31 with Grok (121 convs); Grok quirks: responses use _id not id, Mongo epoch ms timestamps, message can be dict or string, workspace_id=None (projects are image-tool shells)

## Concepts
- OKF bundle
- AgentMemory indexing
- import manifest guard
- facet tagging
- session consolidation

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/scripts/grok_to_okf.py`
- `~/.hermes/scripts/grok_tag.py`
- `~/data/consolidated-okf/import-manifest.json`

_Importance: 6 · Confidence: 1_
