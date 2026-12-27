---
type: discovery
title: Session consolidation skill documentation retrieved
description: Import external AI chat exports into OKF + AgentMemory pipeline
resource: agentmemory://observation/obs_mti8yzo6_d46ebd00e9bc
tags: ["session consolidation", "OKF bundle", "AgentMemory indexing", "import manifest guard", "title-first keyword classification", "AM facets API", "external chat import", "discovery"]
timestamp: 2026-09-01T05:49:18.481754+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 7
confidence: 1
---
# Summary

The session-consolidation skill documents the end-to-end pipeline for importing external AI chat histories (Grok, ChatGPT, Claude, Abacus) into the local OKF + AgentMemory knowledge stack. It covers adapter patterns, the import manifest guard for full-history exports, AM REST API quirks (especially facets requiring targetType), and project/archive placement with verification steps.

## Facts
- Skill: session-consolidation — imports Grok/ChatGPT/Claude/Abacus exports into OKF+AM
- Architecture proven 2026-08-31 with Grok, 121 conversations
- OKF bundle: ~/data/consolidated-okf/bundle/ — canonical copies as <source>__<session_id>.md
- Indexer: ~/.hermes/scripts/okf_to_agentmemory.py (OKF → AM ingest, idempotent, KNOWN_SOURCES patched for platform prefixes)
- Helper CLI: ~/.hermes/scripts/am.py (search, health)
- Import manifest: ~/data/consolidated-okf/import-manifest.json — full-history-export guard recording source, exported_file, sha256, imported_ids[], imported_at
- Adapter: ~/.hermes/scripts/grok_to_okf.py (Grok zip/dir → OKF, pattern reusable per platform)
- Tagger: ~/.hermes/scripts/grok_tag.py (title-first keyword classification → frontmatter tags + AM facets; --dry-run first)
- Plans: ~/.hermes/plans/session-consolidation-plan.md and grok-merge-plan.md
- Pipeline: inspect export → adapter → index → classify+tag → project merge → archive remainder → verify → record
- AM REST quirks: POST /agentmemory/facets requires targetType "memory" (action|memory|observation) + targetId + dimension + value; missing targetType → error body but HTTP 200, must check resp["success"]
- AM REST: POST /agentmemory/memories body {content, concepts[], source}; response {memories:[{id}]}
- Grok schema: conv list shape, id field _id (not id), timestamps Mongo epoch ms, response.message can be dict OR string, all workspace_id=None
- Project merge: copy bucket docs into <project>/<source>-knowledge/ with INDEX.md; canonical copies stay in bundle; verify target path exists first (registry paths may be dead)
- Archive remainder: ~/data/<platform>-archive/<bucket>/ + README.md + assets/manifest.csv (uuid, ext, status, prompt, link)
- Tagging: title-FIRST keyword classification; body-text matching over-captures; review borderline buckets before --apply

## Concepts
- session consolidation
- OKF bundle
- AgentMemory indexing
- import manifest guard
- title-first keyword classification
- AM facets API
- external chat import

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/scripts/grok_to_okf.py`
- `~/.hermes/scripts/grok_tag.py`
- `~/data/consolidated-okf/import-manifest.json`
- `~/.hermes/plans/session-consolidation-plan.md`
- `~/.hermes/plans/grok-merge-plan.md`

_Importance: 7 · Confidence: 1_
