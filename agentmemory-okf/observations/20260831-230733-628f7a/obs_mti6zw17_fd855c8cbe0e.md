---
type: Observation
title: Session consolidation skill: importing AI chat exports into OKF+AM
description: Loaded skill documentation for the session-consolidation workflow (export → OKF → AgentMemory → facets → project/archive)
resource: agentmemory://observation/obs_mti6zw17_fd855c8cbe0e
tags: ["session consolidation", "OKF v0.1 markdown bundle", "AgentMemory ingest indexing", "import manifest deduplication", "facet tagging via REST API", "Grok export schema adaptation", "observation"]
timestamp: 2026-09-01T04:54:01.191127+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 7
confidence: 1
---
# Summary

The agent loaded the session-consolidation skill documentation, which describes a proven pipeline for importing full AI chat histories into the local OKF knowledge bundle and AgentMemory index. The key safeguards are the import manifest (dedupe by imported_ids against full-history re-exports) and the facet API's HTTP 200-but-error-body quirk. This matters because repeated platform exports could otherwise duplicate every conversation.

## Facts
- Skill session-consolidation imports Grok/ChatGPT/Claude/Abacus exports into OKF+AM: export file → OKF v0.1 markdown → AgentMemory index → facet-tag → project/archive placement.
- OKF bundle: ~/data/consolidated-okf/bundle/ holds canonical copies named <source>__<session_id>.md.
- Indexer: ~/.hermes/scripts/okf_to_agentmemory.py (idempotent, skips existing, KNOWN_SOURCES patched for platform prefixes); complement ~/.hermes/scripts/grok_tag.py for re-indexing after frontmatter edits; CLI helper ~/.hermes/scripts/am.py (am.py search/health).
- Import manifest: ~/data/consolidated-okf/import-manifest.json records {source, exported_file, sha256, imported_ids[], imported_at} as the full-history-export guard; adapters must skip ids in imported_ids[] and append new ones per run (verified: re-running Grok zip after import yields 0 new docs).
- Grok adapter: ~/.hermes/scripts/grok_to_okf.py; tagger: ~/.hermes/scripts/grok_tag.py with --dry-run first (title-FIRST keyword classification; body-text matching over-captures because assistant replies mention model names constantly).
- Grok export schema details: id field is _id not id; timestamps are Mongo epoch ms; response.message can be dict or plain string; all workspace_id=None; projects are image-tool shells with zero conversation links.
- AM REST API on localhost:3111 with Bearer from ~/.agentmemory/.env AGENTMEMORY_SECRET; POST /agentmemory/memories body {content, concepts[], source}; POST /agentmemory/facets MUST include targetType "memory" (one of action|memory|observation) plus targetId, dimension, value — missing targetType returns an error body but HTTP 200, so always check resp["success"], not status code.
- Pipeline also includes project merge (copy bucket docs into <project>/<source>-knowledge/ with INDEX.md listing title/date/filename; canonical copies stay in bundle; ls target first because registry paths may be dead, e.g. Leveler pointed at …/Epoxy/Leveler while real folder was …/Epoxy/projects/self-leveling-bed) and archive to ~/data/<platform>-archive/<bucket>/ with README.md manifest plus assets/manifest.csv (uuid, ext, status, prompt, link).
- Verification: facet counts via POST /agentmemory/facets/stats, project_list showing new entries, cross-profile AM search returning imported docs; record manifest entry, plan status, lessons. Plans: ~/.hermes/plans/session-consolidation-plan.md and ~/.hermes/plans/grok-merge-plan.md.

## Concepts
- session consolidation
- OKF v0.1 markdown bundle
- AgentMemory ingest indexing
- import manifest deduplication
- facet tagging via REST API
- Grok export schema adaptation

## Files
- `~/data/consolidated-okf/bundle/`
- `~/data/consolidated-okf/import-manifest.json`
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/.hermes/scripts/grok_to_okf.py`
- `~/.hermes/scripts/grok_tag.py`
- `~/.hermes/scripts/am.py`
- `~/.hermes/plans/session-consolidation-plan.md`
- `~/.hermes/plans/grok-merge-plan.md`

_Importance: 7 · Confidence: 1_
